---
title: "Factory Agent에 RAG 장애 분석을 처음 붙인 과정"
description: "Vector Search 결과를 Context로 만들고 Gemini에 전달해 근거 기반 장애 분석을 생성하도록 Factory Agent의 첫 RAG 파이프라인을 구현한 과정을 정리합니다."
publishedAt: 2026-08-14
tags: ["AI", "RAG", "FastAPI", "Gemini", "Factory Agent", "Development"]
draft: false
---

Vector Search까지 구현하고 나니 다음 질문이 생겼습니다.

> **관련 장애를 찾는 것에서 끝나지 않고, 찾은 장애를 근거로 원인과 조치까지 설명하게 만들 수 없을까?**

이 질문에서 Factory Agent의 첫 `RAG (Retrieval-Augmented Generation, 검색 증강 생성)` 파이프라인을 구현했습니다.

## 검색과 RAG는 다르다

DAY3까지의 Vector Search는 관련 장애를 찾아주는 기능이었습니다.

```text
사용자 질문
→ Embedding
→ Vector Search
→ 유사 장애 목록
```

하지만 사용자가 원하는 것은 단순한 장애 목록보다 다음에 가까웠습니다.

```text
예상 원인
우선 확인할 항목
권장 조치
근거가 된 장애이력
```

그래서 검색 결과를 LLM에 전달하는 구조가 필요했습니다.

```text
User Query
↓
Vector Search
↓
Relevant Incidents
↓
Context 생성
↓
Prompt 생성
↓
Gemini
↓
근거 기반 분석 결과
```

## 구현을 역할별로 나눴다

한 Service에 검색, Prompt, Gemini 호출을 모두 넣지 않고 역할을 분리했습니다.

```text
VectorSearchService
→ 관련 장애 검색

RagContextService
→ 검색 결과를 LLM용 Context로 변환

RagPromptService
→ 질문 + Context를 Prompt로 구성

LlmService
→ Gemini 호출

RagService
→ 전체 흐름 조정
```

이 구조를 선택한 이유는 이후 검색 방식이나 LLM이 바뀌더라도 한 부분만 교체할 수 있게 하기 위해서였습니다.

## Context에는 무엇을 넣었나

검색된 Incident에서 다음 필드를 Context에 포함했습니다.

```text
Equipment
Process
Symptom
Cause
Action
Result
Similarity
```

단순히 장애 제목만 전달하지 않고, 과거 장애에서 실제 원인과 조치까지 함께 넣어야 LLM이 근거 있는 답을 만들 수 있기 때문입니다.

## Prompt에서 가장 중요했던 규칙

Prompt에는 다음 원칙을 넣었습니다.

```text
제공된 과거 장애 이력을 근거로만 답변
없는 내용을 임의로 추측하지 않기
근거가 부족하면 판단하기 어렵다고 명시
```

답변 형식도 고정했습니다.

```text
1. 예상 원인
2. 우선 확인할 항목
3. 권장 조치
4. 참고한 장애 이력
```

여기서 중요한 점은 LLM을 더 똑똑하게 만드는 것이 아니라 **답변이 검색된 데이터에 머무르도록 제한하는 것**이었습니다.

## Sources를 별도로 반환했다

`POST /rag/analyze` 응답에는 자연어 답변뿐 아니라 Sources도 함께 반환하도록 했습니다.

```text
answer
sources
```

Sources에는 다음 정보를 포함했습니다.

```text
incident_id
equipment_name
symptom
similarity
```

이렇게 하면 사용자가 답변만 보는 것이 아니라 **어떤 장애이력을 근거로 답했는지 확인**할 수 있습니다.

## Top-K만으로는 부족했다

구현하면서 한 가지 문제가 보였습니다.

Vector Search에서 `top_k=3`을 사용하면 질문과 크게 관련이 없어도 무조건 상위 3개가 반환될 수 있습니다.

그래서 `Similarity Threshold (유사도 임계값)`를 추가했습니다.

```text
Top-K
+
Similarity Threshold
```

이를 통해 일정 유사도 이하의 결과는 Context에서 제외할 수 있게 했습니다.

이 단계에서 배운 점은 **검색 결과 개수와 검색 결과 품질은 다른 문제**라는 것이었습니다.

## 테스트

LLM 호출을 실제 Gemini에만 의존하면 테스트가 불안정해질 수 있어 LLM은 Mock 처리했습니다.

검증한 내용은 다음과 같습니다.

- 관련 Incident 검색
- Context 생성
- Prompt 생성
- Sources 반환
- Similarity Threshold 적용
- API 응답 구조

전체 테스트 결과는:

```text
14 passed
```

였습니다.

기존 검색 기능을 유지하면서 RAG 기능을 추가했다는 점도 함께 확인했습니다.

## 이번 단계에서 가장 중요했던 이해

처음에는 DB에서 데이터를 읽어서 Gemini에 넣으면 그것이 RAG라고 생각하기 쉬웠습니다.

하지만 실제로 구현하면서 구조를 이렇게 구분하게 됐습니다.

```text
DB
= 원본 데이터 저장소

Retrieval
= 질문과 관련 있는 데이터를 찾는 과정

Context
= 검색 결과를 LLM이 사용할 수 있게 정리한 정보

Generation
= Context를 근거로 답변을 생성하는 과정
```

즉 **DB가 있다고 RAG가 되는 것이 아니라, 질문에 맞는 정보를 검색하고 그 결과를 생성 단계에 연결해야 RAG가 됩니다.**

## 다음 단계

RAG 파이프라인은 동작했지만 검색 품질이 곧 답변 품질이라는 문제가 남았습니다.

```text
검색이 틀리면
↓
Context가 틀리고
↓
LLM 답변도 틀릴 가능성이 커진다
```

그래서 다음 단계에서는 Keyword Search와 Vector Search를 결합하고, `Hit@1`, `Hit@3`, `MRR` 같은 지표로 Retrieval 자체를 평가하기로 했습니다.

## 정리

DAY4는 Factory Agent가 단순 검색 API에서 **검색 결과를 근거로 분석하는 AI 시스템**으로 넘어간 첫 단계였습니다.

핵심 구현 흐름은 다음과 같습니다.

```text
Vector Search
→ Context
→ Prompt
→ Gemini
→ Answer + Sources
```

그리고 가장 크게 배운 점은 이것입니다.

> **RAG의 핵심은 LLM 자체가 아니라, 어떤 근거를 찾아서 어떤 형태로 LLM에 전달하느냐에 있다.**
