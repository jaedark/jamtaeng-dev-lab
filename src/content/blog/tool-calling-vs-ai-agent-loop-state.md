---
title: "Tool Calling과 AI Agent는 뭐가 다를까? Agent Loop와 State 직접 구현하기"
description: "Tool Calling, Agent Loop, State, Execution Trace의 차이를 정리하고 Factory Agent에서 실제 multi-step Tool Calling을 구현·검증한 과정을 함께 설명합니다."
publishedAt: 2026-08-26
tags: ["Concept", "AI", "Agent", "Tool Calling", "Agent Loop", "State", "Architecture"]
draft: false
---

AI Agent를 공부하면서 가장 먼저 헷갈렸던 질문은 이것이었습니다.

> **Tool Calling이 가능하면 이미 Agent 아닌가?**

LLM이 필요한 함수를 고르고, 실제 데이터를 조회하고, 그 결과로 답변까지 만들어준다면 충분히 Agent처럼 보입니다.

하지만 직접 구현해보니 `Tool Calling (도구 호출)`과 `AI Agent (AI 에이전트)` 사이에는 분명한 차이가 있었습니다.

이번 글에서는 `Tool Calling`, `Agent Loop`, `State`, `Execution Trace`를 개념부터 정리하고, Factory Agent에서 실제로 어떻게 구현했는지 함께 기록합니다.

## 먼저 용어부터 정리

이번 글에서 계속 등장하는 용어를 먼저 정리합니다.

- **Tool Calling (도구 호출)**: LLM이 어떤 Tool을 어떤 Argument로 호출할지 선택하는 방식
- **Agent (에이전트)**: 목표 달성을 위해 현재 상태와 실행 결과를 바탕으로 다음 행동을 결정하는 시스템
- **Agent Loop (에이전트 반복 루프)**: 판단 → 행동 → 결과 관찰 → 재판단을 반복하는 구조
- **State (상태)**: Agent가 현재 작업을 수행하면서 보유하고 있는 정보
- **Agent Step (에이전트 단계)**: Agent가 수행한 한 번의 행동 단위
- **Execution Trace (실행 추적)**: Agent가 어떤 행동을 어떤 순서로 실행했는지 남긴 기록
- **Termination Reason (종료 사유)**: Agent가 정상 완료 또는 실패한 이유
- **max_steps**: Agent가 무한 반복하지 않도록 제한하는 최대 실행 횟수

이 용어들을 따로 외우기보다 하나의 실행 흐름으로 연결해서 이해하는 것이 훨씬 쉬웠습니다.

## Tool Calling은 무엇인가

예를 들어 Factory Agent에 다음 Tool이 있다고 가정합니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

사용자가 다음과 같이 질문합니다.

```text
Robot-01 장애 이력 알려줘
```

LLM은 이 요청을 보고 `get_equipment_incidents`가 적절하다고 판단할 수 있습니다.

중요한 점은 **LLM이 Python 함수를 직접 실행하는 것은 아니라는 것**입니다.

실제 구조는 다음과 같습니다.

```text
사용자 질문
↓
LLM
↓
"get_equipment_incidents를 호출하세요"
↓
Application
↓
실제 Python Tool 실행
↓
Tool Result
↓
LLM
↓
최종 자연어 답변
```

역할을 나누면 더 명확합니다.

```text
LLM
= 어떤 Tool을 사용할지 판단

Application
= 실제 Tool 실행
```

즉 Tool Calling은 LLM에게 외부 기능을 사용할 수 있는 **선택 인터페이스**를 제공하는 방식이라고 이해할 수 있습니다.

## 단순 Tool Calling의 한계

한 번의 Tool 호출만으로 충분한 요청도 많습니다.

하지만 다음 요청은 조금 다릅니다.

```text
모터 과열과 비슷한 장애를 찾고,
그중 가장 관련 있는 장애의 상세 원인과 조치를 확인해줘.
```

이 요청은 최소 두 단계가 필요합니다.

```text
1. 유사 장애 검색
2. 검색 결과 중 하나를 다시 상세 조회
```

단순히 다음 흐름으로 끝난다면:

```text
User
→ LLM
→ search_incidents
→ Answer
```

첫 번째 Tool 결과에서 얻은 정보를 이용해 다음 행동을 선택할 수 없습니다.

이 지점에서 `Agent Loop (에이전트 반복 루프)`가 필요해졌습니다.

## Agent Loop란 무엇인가

Agent Loop는 Tool 실행 결과를 다시 LLM의 입력으로 넣고 다음 행동을 재판단하는 구조입니다.

```text
판단
↓
Tool 실행
↓
결과 관찰
↓
다시 판단
↓
필요하면 다음 Tool 실행
↓
최종 답변
```

개념적으로 코드를 단순화하면 다음과 같습니다.

```python
while True:
    response = llm(state)

    if response.has_tool_call:
        result = execute_tool(response.tool_call)
        state.append(result)
        continue

    return response.text
```

핵심은 반복 횟수가 아닙니다.

**Tool Result를 다음 판단에 사용할 수 있다는 것**이 핵심입니다.

## Factory Agent에서 실제 multi-step을 확인했다

Factory Agent에서 실제 Gemini Manual Test를 진행했습니다.

질의는 다음과 같았습니다.

```text
모터가 너무 뜨거워졌어.
유사 장애를 찾은 다음 가장 관련 있는 장애이력의
상세 원인과 조치를 확인해줘.
```

실제 실행 순서는 다음과 같았습니다.

```text
Step 1
search_incidents(query="모터 과열")
↓
검색 결과 반환
↓
incident_id 확인

Step 2
get_incident(incident_id=4)
↓
상세 장애이력 조회

Final Answer
```

여기서 중요하게 본 부분은 `incident_id=4`입니다.

이 값은 처음부터 코드에 정해둔 것이 아닙니다.

첫 번째 `search_incidents` 결과에서 반환된 ID를 LLM이 확인한 뒤, 다음 행동인 `get_incident`의 Argument로 사용했습니다.

```text
첫 번째 Tool Result
↓
다음 Tool의 Input
```

이 흐름을 실제 모델에서 확인하면서 Tool Calling과 Agent의 차이가 훨씬 명확해졌습니다.

## Agent는 Tool을 많이 호출하는 시스템이 아니다

처음에는 Multi-step이 많이 발생해야 Agent답다고 생각하기 쉽습니다.

하지만 실제 목적은 Tool 호출 횟수를 늘리는 것이 아닙니다.

```text
좋지 않은 기준
= Tool을 많이 호출했는가?

좋은 기준
= 목표를 달성하는 데 필요한 행동을 선택했는가?
```

예를 들어 사용자가:

```text
Robot-01 장애 이력 알려줘
```

라고 요청했는데 첫 Tool 결과만으로 충분하다면:

```text
get_equipment_incidents
→ Answer
```

로 끝나는 것이 자연스럽습니다.

반대로 추가 상세 확인이 필요하면:

```text
search_incidents
→ get_incident
→ Answer
```

처럼 다음 행동을 선택하면 됩니다.

Agent의 핵심은 **필요한 행동을 필요한 순서로 선택하는 것**입니다.

## Agent Loop가 생기면 State가 필요하다

Loop를 만들고 나니 다음 질문이 생겼습니다.

> Agent는 이전에 무엇을 했는지 어떻게 기억할까?

이때 필요한 것이 `State (상태)`입니다.

DAY8 구현에서는 우선 Conversation State를 누적했습니다.

```text
[0] User Message
[1] Model Tool Call
[2] Tool Result
[3] Model Tool Call
[4] Tool Result
...
```

이 정보가 있어야 두 번째 LLM 호출에서 첫 번째 Tool 결과를 참고할 수 있습니다.

하지만 시스템이 조금만 복잡해져도 Conversation만으로는 부족합니다.

다음 정보도 필요해졌습니다.

```text
현재 몇 번째 Step인가?
Agent는 실행 중인가?
완료됐는가?
실패했는가?
왜 종료됐는가?
어떤 Tool에서 문제가 발생했는가?
```

그래서 DAY9에서는 상태를 명시적으로 관리하는 `AgentState`를 추가했습니다.

```text
AgentState
├─ conversation
├─ steps
├─ current_step
├─ max_steps
├─ status
├─ termination_reason
├─ final_answer
└─ error
```

## Agent Status와 Termination Reason

Agent 실행 상태는 다음 세 가지로 구분했습니다.

```text
running
completed
failed
```

그리고 단순히 실패했다는 것만 남기지 않고 `Termination Reason (종료 사유)`도 분리했습니다.

```text
final_answer
max_steps_exceeded
tool_error
invalid_tool
invalid_arguments
llm_error
```

정상 종료라면:

```json
{
  "status": "completed",
  "termination_reason": "final_answer"
}
```

반복 제한을 초과했다면:

```json
{
  "status": "failed",
  "termination_reason": "max_steps_exceeded"
}
```

처럼 상태를 해석할 수 있게 됩니다.

## max_steps는 왜 필요한가

Agent는 반복 구조이기 때문에 종료 조건이 없으면 잘못된 상황에서 계속 Tool을 호출할 수 있습니다.

```text
Tool A
↓
Tool B
↓
Tool A
↓
Tool B
↓
...
```

이를 막기 위해 최대 실행 횟수를 제한했습니다.

```text
max_steps = 5
```

`max_steps`는 단순 편의 기능이 아니라 Agent가 통제되지 않는 반복에 들어가지 않도록 하는 기본적인 `Guardrail (가드레일, 안전장치)` 역할도 합니다.

## Execution Trace란 무엇인가

State와 함께 중요해진 것이 `Execution Trace (실행 추적)`입니다.

최종 답변만 보면 Agent가 실제로 어떤 일을 했는지 알 수 없습니다.

그래서 각 행동을 `AgentStep`으로 남겼습니다.

```text
AgentStep
├─ step
├─ tool_called
├─ tool_arguments
├─ tool_result
├─ success
└─ error
```

실제 응답에서는 다음처럼 확인할 수 있습니다.

```json
{
  "steps": [
    {
      "step": 1,
      "tool_called": "search_incidents",
      "tool_arguments": {
        "query": "모터 과열"
      },
      "success": true
    },
    {
      "step": 2,
      "tool_called": "get_incident",
      "tool_arguments": {
        "incident_id": 4
      },
      "success": true
    }
  ]
}
```

이 기록이 있으면 다음 질문에 답할 수 있습니다.

```text
Agent가 어떤 Tool을 사용했는가?
어떤 Argument를 전달했는가?
몇 번째 Step에서 실패했는가?
최종 답변까지 어떤 경로를 거쳤는가?
```

향후 UI의 Agent Activity나 Observability에서도 이 정보가 중요한 기반이 됩니다.

## State와 Execution Trace의 차이

둘은 비슷해 보이지만 역할이 다릅니다.

### State

현재 Agent가 가지고 있는 작업 상태입니다.

```text
현재 Step
현재 Status
Conversation
Final Answer
Error
```

### Execution Trace

지금까지 Agent가 실제로 지나온 실행 경로입니다.

```text
Step 1 search_incidents
Step 2 get_incident
```

한 문장으로 줄이면:

```text
State
= 지금 Agent가 어떤 상태인가

Execution Trace
= 지금까지 Agent가 무엇을 했는가
```

입니다.

## 실제 개발에서 어떻게 바뀌었나

DAY8에서는 Single Agent와 Agent Loop를 먼저 만들었습니다.

핵심 흐름은 다음과 같았습니다.

```text
사용자 요청
↓
LLM 판단
↓
Tool 실행
↓
Tool Result를 Conversation에 추가
↓
LLM 재판단
↓
Final Answer
```

DAY9에서는 Loop 자체를 다시 구현하지 않고 실행 상태를 명확하게 만들었습니다.

성공 응답에는 다음 정보가 추가됐습니다.

```json
{
  "answer": "...",
  "steps": [],
  "total_steps": 2,
  "status": "completed",
  "termination_reason": "final_answer"
}
```

실패 시에는 내부 `AgentState`에 실패 이유와 Error를 보존하도록 했습니다.

기존 API의 400 응답 동작은 유지하면서 내부적으로는 실패 상태를 잃지 않도록 한 것입니다.

## 테스트 결과

Agent Loop 구현 이후 테스트는 다음과 같이 증가했습니다.

```text
DAY8
39 passed

DAY9
41 passed
```

DAY9에서 검증한 주요 시나리오는 다음과 같습니다.

- Tool 1회 실행 후 정상 종료
- Tool 2회 실행 후 정상 종료
- Tool 없이 바로 답변
- `max_steps` 초과
- Tool 실행 오류
- 실패 Step의 `success=false`, `error` 기록
- 정상 종료 시 `status=completed`
- 정상 종료 시 `termination_reason=final_answer`

그리고 Mock 테스트뿐 아니라 실제 Gemini에서도 다시 다음 2-step이 확인됐습니다.

```text
search_incidents
→ get_incident
→ final answer
```

## 외부 API 오류와 Agent 로직 오류는 구분해야 한다

실제 LLM API를 사용하면 Agent 코드와 무관한 문제도 발생할 수 있습니다.

이번 과정에서는 다음과 같은 외부 환경 문제가 있었습니다.

```text
429 RESOURCE_EXHAUSTED
503 UNAVAILABLE
```

이런 오류를 모두 "Agent가 잘못 동작했다"고 보면 원인을 잘못 판단하게 됩니다.

따라서 운영 환경에서는 다음을 구분해야 합니다.

```text
Agent Logic Error
Tool Error
LLM API Error
Network Error
Rate Limit
```

DAY9에서 `termination_reason`을 명시적으로 나눈 이유도 이후 이런 실패를 추적하기 위한 준비라고 볼 수 있습니다.

## Tool Calling과 Agent의 차이를 다시 정리

이번 구현을 통해 가장 간단하게 정리한 차이는 다음과 같습니다.

```text
Tool Calling
= 무엇을 실행할지 선택

Agent
= 실행 결과를 보고 다음 행동까지 다시 선택
```

전체 구조로 보면:

```text
Tool Calling
User → LLM → Tool → Answer

Agent
User → LLM → Tool
             ↓
           Result
             ↓
            LLM
             ↓
          Next Tool
             ↓
          Result
             ↓
           Answer
```

입니다.

## Agent의 가장 작은 구성

지금까지 구현한 내용을 기준으로 Agent를 아주 단순하게 표현하면 다음처럼 이해할 수 있었습니다.

```text
LLM
+
Tool
+
Loop
+
State
```

여기에 시스템이 커지면서 다음 요소가 추가됩니다.

```text
Multi-Agent
Orchestration
Memory
Human Approval
Observability
Retry / Fallback
MCP
```

처음부터 복잡한 Agent Framework를 사용하는 것보다 작은 Agent Loop를 직접 만들어보니 각 구성요소가 왜 필요한지 훨씬 쉽게 이해할 수 있었습니다.

## 오늘의 용어 정리

| 용어 | 의미 |
|---|---|
| Tool Calling | LLM이 사용할 Tool과 Argument를 선택 |
| Agent | 목표에 따라 다음 행동을 선택하는 실행 시스템 |
| Agent Loop | 행동 → 관찰 → 재판단 반복 |
| State | Agent가 현재 보유한 작업 정보 |
| Agent Step | Agent의 한 번의 행동 단위 |
| Execution Trace | Agent가 실제 수행한 행동 기록 |
| Termination Reason | Agent가 종료된 이유 |
| max_steps | Agent 반복 횟수 제한 |
| Guardrail | 잘못된 실행을 제한하는 안전장치 |

## 한 문장으로 정리

**AI Agent는 단순히 Tool을 사용할 수 있는 LLM이 아니라, Tool 결과를 관찰하고 목표를 달성할 때까지 다음 행동을 결정할 수 있는 실행 구조입니다.**

다음 단계에서는 하나의 Agent를 여러 역할로 나누는 `Multi-Agent (멀티 에이전트)`와 여러 Agent의 흐름을 조정하는 `Orchestration (오케스트레이션, 작업 흐름 조정)`을 공부할 예정입니다.
