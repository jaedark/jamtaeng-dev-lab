---
title: "Tool Calling 핵심 개념: LLM은 도구를 어떻게 선택하고 실행할까?"
description: "Tool Calling, Function Declaration, Tool Schema, Tool Registry, Argument Validation, Function Response의 역할과 실제 실행 흐름을 정리한 개념 노트"
publishedAt: 2026-08-21
tags: ["Concept", "AI", "LLM", "Tool Calling", "Function Calling", "Architecture"]
draft: false
---

LLM이 외부 데이터나 기능을 사용하게 만들고 싶을 때 가장 먼저 등장하는 개념이 `Tool Calling (도구 호출)`입니다.

Tool Calling을 처음 보면 LLM이 함수를 직접 실행하는 것처럼 느껴질 수 있습니다. 하지만 실제 구조는 다릅니다.

## 가장 먼저 기억할 한 문장

```text
LLM은 Tool을 선택하고
Application이 Tool을 실행한다.
```

이 구분이 Tool Calling의 핵심입니다.

## 전체 실행 흐름

```text
User Request
↓
LLM
↓
Tool 선택 + Arguments 생성
↓
Application
↓
Tool 실행
↓
Tool Result
↓
LLM
↓
Final Answer
```

LLM은 실행 권한을 직접 갖는 것이 아니라 어떤 기능이 필요한지 구조화된 형태로 요청합니다.

## Tool Calling (도구 호출)

`Tool Calling (도구 호출)`은 LLM에게 사용 가능한 함수 목록과 입력 형식을 알려주고, 사용자의 요청에 따라 적절한 Tool과 Argument를 선택하게 하는 방식입니다.

예를 들어 다음 Tool이 있다고 가정합니다.

```text
search_incidents(query, top_k)
get_incident(incident_id)
get_equipment_incidents(equipment_name)
```

사용자가:

```text
Robot-01 장애 이력을 알려줘
```

라고 하면 LLM은 다음과 같은 판단을 할 수 있습니다.

```text
Tool: get_equipment_incidents
Arguments:
  equipment_name = "Robot-01"
```

## Function Declaration (함수 선언)

`Function Declaration (함수 선언)`은 LLM에게 Tool의 이름, 설명, 입력값 구조를 알려주는 정의입니다.

개념적으로는 다음 정보가 포함됩니다.

```text
name
= get_incident

description
= 장애 ID로 상세 장애이력을 조회한다

parameters
= incident_id: integer
```

LLM은 Python 함수 구현 자체를 읽고 판단하는 것이 아니라 이런 선언 정보를 보고 어떤 Tool을 사용할지 결정합니다.

따라서 Tool Description을 명확하게 작성하는 것이 중요합니다.

## Tool Schema (도구 스키마)

`Tool Schema (도구 스키마)`는 Tool이 받을 수 있는 Argument의 구조와 타입을 정의합니다.

예:

```json
{
  "incident_id": 4
}
```

Schema가 있으면 다음과 같은 오류를 검증할 수 있습니다.

```text
incident_id 누락
문자열을 정수 필드에 전달
허용되지 않은 필드 전달
```

LLM이 생성한 값은 항상 신뢰할 수 있는 것이 아니므로 Application에서 다시 검증해야 합니다.

## Argument Validation (인자 검증)

`Argument Validation (인자 검증)`은 LLM이 만든 Tool Argument가 실제 함수가 요구하는 형식인지 확인하는 과정입니다.

```text
LLM Output
↓
Argument Validation
↓
정상 → Tool 실행
오류 → 실행 거부
```

Pydantic 같은 검증 도구를 사용하면 타입과 필수 필드를 명확하게 관리할 수 있습니다.

## Tool Registry (도구 레지스트리)

`Tool Registry (도구 레지스트리)`는 사용할 수 있는 Tool을 이름과 실제 함수로 연결해 관리하는 목록입니다.

```text
"search_incidents" → search_incidents()
"get_incident" → get_incident()
```

LLM이 임의의 함수 이름을 생성했다고 해서 그대로 실행하면 안 됩니다.

Application은 Registry에 등록된 Tool만 실행해야 합니다.

## Allowlist (허용 목록)

`Allowlist (허용 목록)`은 실행 가능한 기능을 미리 제한하는 보안 방식입니다.

```text
LLM이 요청한 Tool
↓
등록된 Tool인가?
↓
YES → 실행 검토
NO  → 거부
```

Tool Calling에서 중요한 보안 원칙 중 하나입니다.

LLM에게 시스템 전체의 임의 함수를 실행할 수 있는 권한을 주는 것이 아니라 필요한 기능만 제한적으로 노출해야 합니다.

## Tool Result와 Function Response

Tool이 실행되면 결과를 다시 LLM에게 전달해야 합니다.

예를 들어:

```json
{
  "id": 4,
  "equipment": "Conveyor-01",
  "cause": "Cooling fan malfunction"
}
```

이 결과를 LLM의 Conversation Context에 Function Response 형태로 추가합니다.

```text
User
↓
LLM Tool Call
↓
Application Tool 실행
↓
Function Response
↓
LLM
↓
사용자가 읽을 수 있는 답변
```

LLM은 Tool Result를 읽고 자연어 답변으로 변환합니다.

## Tool Calling과 RAG의 차이

둘은 비슷해 보이지만 목적이 다릅니다.

```text
RAG
= 관련 문서를 검색해서 Context에 넣는다

Tool Calling
= 필요한 기능을 LLM이 선택한다
```

예를 들어:

```text
RAG
search_incidents를 코드에서 미리 호출
↓
결과를 LLM에게 전달
```

반면 Tool Calling에서는:

```text
사용자 요청
↓
LLM이 search_incidents가 필요한지 판단
↓
Application 실행
```

즉 RAG는 데이터 검색 아키텍처에 가깝고, Tool Calling은 LLM이 Application 기능을 선택할 수 있게 만드는 인터페이스에 가깝습니다.

## Tool Calling과 Agent의 차이

Tool Calling만으로도 LLM이 외부 기능을 사용할 수 있습니다.

하지만 한 번 Tool을 실행한 뒤 바로 답변하는 구조라면 보통 Single-step입니다.

```text
User
→ LLM
→ Tool
→ Result
→ Answer
```

Agent는 Tool Result를 보고 다음 행동을 다시 선택할 수 있습니다.

```text
User
→ LLM
→ Tool A
→ Result
→ LLM 재판단
→ Tool B
→ Result
→ Answer
```

즉 Tool Calling은 Agent를 구성하는 중요한 기능이지만 Tool Calling 자체가 곧 Agent 전체 구조를 의미하는 것은 아닙니다.

## Tool Description이 중요한 이유

LLM은 Tool 이름만 보고 정확히 판단하지 않습니다.

다음 정보가 판단에 영향을 줍니다.

```text
Tool Name
Description
Parameter Name
Parameter Description
Conversation Context
```

설명이 너무 모호하면 비슷한 Tool 사이에서 잘못된 선택을 할 수 있습니다.

반대로 Tool을 특정 순서로 사용하도록 Description을 과도하게 강제하면 모델의 판단을 왜곡할 수도 있습니다.

좋은 Tool Description은 **언제 사용해야 하는지 명확하게 설명하되 불필요하게 실행 순서를 강제하지 않는 것**이 중요합니다.

## 테스트에서는 실제 LLM과 Tool 로직을 분리한다

Tool Calling 테스트를 매번 실제 Gemini API로 실행하면 다음 문제가 생길 수 있습니다.

```text
Rate Limit
Network Error
API 비용
모델 응답의 비결정성
```

그래서 자동 테스트에서는 LLM Response를 Mock으로 만들고 다음을 검증하는 방식이 유용합니다.

```text
올바른 Tool이 실행되는가?
Argument가 검증되는가?
지원하지 않는 Tool을 거부하는가?
Tool Result가 다시 Conversation에 추가되는가?
```

그리고 실제 LLM 연동은 별도의 Manual Test로 확인합니다.

## 핵심 용어 정리

| 용어 | 의미 |
|---|---|
| Tool Calling | LLM이 사용할 Tool과 Argument를 선택하는 방식 |
| Function Declaration | LLM에게 Tool의 이름·설명·입력 구조를 알려주는 정의 |
| Tool Schema | Tool Argument의 데이터 구조 |
| Argument Validation | LLM이 생성한 인자를 실행 전에 검증 |
| Tool Registry | Tool 이름과 실제 함수를 연결하는 목록 |
| Allowlist | 실행 가능한 Tool만 허용하는 방식 |
| Function Response | Tool 실행 결과를 LLM에게 다시 전달하는 메시지 |
| Single-step | 한 번의 Tool 실행 후 답변하는 구조 |

## 한 문장 정리

**Tool Calling은 LLM이 직접 함수를 실행하는 기능이 아니라, 사용 가능한 Tool 중 무엇을 어떤 Argument로 호출할지 결정하고 Application이 검증·실행하도록 연결하는 구조입니다.**
