---
title: "Factory Agent에 Gemini Tool Calling을 붙인 과정"
description: "RAG로 답변만 생성하던 구조에서 벗어나 Gemini가 필요한 Tool과 Argument를 선택하고 애플리케이션이 실제 Python 함수를 실행하도록 확장한 개발 기록입니다."
publishedAt: 2026-08-21
tags: ["AI", "Tool Calling", "Gemini", "FastAPI", "Factory Agent", "Development"]
draft: false
---

RAG까지 구현한 뒤에는 한 가지 한계가 분명했습니다.

> **AI가 답변만 만드는 것이 아니라, 필요할 때 실제 기능을 선택해서 실행하게 할 수 없을까?**

이 질문에서 DAY7에는 `Tool Calling (도구 호출)`을 구현했습니다.

## RAG와 Tool Calling의 차이

RAG는 관련 데이터를 검색해서 LLM의 Context로 전달하는 구조입니다.

```text
User
→ Retrieval
→ Context
→ LLM
→ Answer
```

반면 Tool Calling은 LLM이 사용자의 요청을 보고 어떤 기능이 필요한지 판단합니다.

```text
User
→ LLM
→ Tool 선택
→ Application이 실제 함수 실행
→ Tool Result
→ LLM
→ Answer
```

여기서 가장 중요한 점은 **LLM이 Python 함수를 직접 실행하지 않는다는 것**입니다.

LLM은 Tool 이름과 Argument를 제안하고, 실제 실행은 애플리케이션이 담당합니다.

## Incident Tool을 세 가지로 만들었다

Factory Agent에서 첫 Tool은 장애이력 조회에만 집중했습니다.

```text
search_incidents(query, top_k=3)
get_incident(incident_id)
get_equipment_incidents(equipment_name)
```

역할은 각각 다음과 같습니다.

- `search_incidents`: 자연어 질의로 유사 장애 검색
- `get_incident`: 특정 장애 ID 상세 조회
- `get_equipment_incidents`: 특정 설비의 장애 이력 조회

기존 Service를 다시 구현하지 않고 Tool Layer에서 재사용하도록 구성했습니다.

## Tool Schema를 LLM에 알려줬다

Gemini가 Tool을 선택하려면 각 Tool의 이름, 설명, Argument 구조를 알아야 합니다.

그래서 Function Declaration을 구성했습니다.

개념적으로는 다음과 같습니다.

```text
Tool Name
Description
Arguments Schema
```

예를 들어 `get_incident`라면:

```text
name = get_incident
argument = incident_id: int
```

형태로 모델에 전달합니다.

## Allowlist와 Argument Validation을 넣었다

LLM이 반환한 Tool 이름을 그대로 실행하면 위험합니다.

그래서 등록된 Tool만 실행하도록 Registry/Allowlist를 두었습니다.

```text
LLM Tool Call
↓
등록된 Tool인가?
↓
Argument가 Schema에 맞는가?
↓
Application이 실행
```

Argument는 Pydantic Model로 검증했습니다.

잘못된 Tool이나 Argument가 들어오면 `ValueError`로 처리하고 API에서는 400으로 반환하도록 했습니다.

## 실제 실행 흐름

`POST /tools/chat` 요청은 다음 순서로 동작합니다.

```text
1. 사용자 자연어 요청
2. Gemini 호출
3. Function Call 확인
4. Tool 이름/Argument Validation
5. Python Tool 실행
6. Tool Result를 Gemini에 다시 전달
7. 최종 자연어 답변 생성
```

즉 모델이 데이터베이스를 직접 읽는 것이 아니라 **애플리케이션이 통제하는 Tool을 통해서만 접근**하게 했습니다.

## 실제 Gemini에서도 확인했다

Mock 테스트만으로 끝내지 않고 실제 Gemini로 수동 검증했습니다.

자연어 요청을 넣었을 때 Gemini가 적절한 Incident Tool과 Argument를 선택하고, 애플리케이션이 실제 함수를 실행한 뒤 결과를 기반으로 답변하는 흐름을 확인했습니다.

이 단계에서 처음으로 Factory Agent가 단순한 RAG 응답 시스템에서 **행동 가능한 AI 구조**로 넘어갔다고 느꼈습니다.

## 테스트

다음 항목들을 테스트했습니다.

- Tool Schema 생성
- Tool Registry
- 올바른 Tool 선택 처리
- Argument Validation
- 존재하지 않는 Tool 거부
- Tool 실행 결과 반환
- `/tools/chat` API

전체 결과는:

```text
33 passed
2 warnings
```

였습니다.

## 구현 후 드러난 한계

DAY7 구조에서는 Tool을 한 번만 선택할 수 있었습니다.

예를 들어:

```text
유사 장애를 찾아서
그중 가장 관련 있는 장애의 상세 원인도 확인해줘
```

라는 요청은 사실 다음 두 행동이 필요합니다.

```text
search_incidents
↓
검색 결과 확인
↓
get_incident
```

하지만 DAY7 구조는 첫 Tool 실행 후 바로 최종 답변 단계로 이동했습니다.

이 한계가 다음 단계의 `Agent Loop (에이전트 반복 루프)`를 구현하게 된 직접적인 이유였습니다.

## 정리

DAY7에서 구현한 구조는 다음과 같습니다.

```text
LLM
→ Tool 선택
→ Validation
→ Application 실행
→ Result
→ LLM Answer
```

이 단계에서 가장 중요하게 이해한 것은:

> **Tool Calling은 LLM에게 실행 권한을 통째로 주는 것이 아니라, 애플리케이션이 허용한 기능 중 무엇을 사용할지 선택하게 만드는 인터페이스다.**

다음 단계에서는 Tool Result를 보고 다시 다음 Tool을 선택할 수 있도록 이 구조를 Agent Loop로 확장했습니다.
