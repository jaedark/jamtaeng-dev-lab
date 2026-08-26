---
title: "AI Agent 핵심 개념 정리: Tool Calling, Agent Loop, State, Trace"
description: "AI Agent를 이해할 때 자주 헷갈리는 Tool Calling, Agent Loop, State, Execution Trace, Termination Condition의 차이와 관계를 한 번에 정리합니다."
publishedAt: 2026-08-26
tags: ["Concept", "AI", "Agent", "Tool Calling", "Agent Loop", "State", "Execution Trace"]
draft: false
---

AI Agent를 공부하다 보면 용어가 빠르게 늘어납니다.

`Tool Calling`, `Agent Loop`, `State`, `Execution Trace`, `Termination Condition` 같은 단어를 각각 보면 이해할 수 있는데, 막상 서로 어떤 관계인지 설명하려면 헷갈리기 쉽습니다.

이 글은 구현 과정보다 **개념 자체를 빠르게 복습하기 위한 기술 노트**입니다.

핵심 질문은 하나입니다.

> **AI Agent는 어떤 구조로 생각하고, 행동하고, 기억하고, 멈추는가?**

## 전체 구조 먼저 보기

AI Agent의 가장 단순한 실행 흐름을 먼저 보면 다음과 같습니다.

```text
User Request
↓
LLM 판단
↓
Tool 선택
↓
Application이 Tool 실행
↓
Tool Result
↓
State 업데이트
↓
Execution Trace 기록
↓
LLM 재판단
↓
종료 조건 확인
↓
Final Answer
```

이 구조 안에서 각 용어의 역할을 하나씩 보면 이해가 훨씬 쉽습니다.

---

## 1. Tool Calling (도구 호출)

`Tool Calling (도구 호출)`은 LLM이 **어떤 Tool을 어떤 Argument로 호출할지 선택하는 방식**입니다.

예를 들어 다음과 같은 Tool이 있다고 가정합니다.

```text
search_incidents
get_incident
get_equipment_history
```

사용자가 다음과 같이 질문합니다.

```text
Robot-01 장애 이력을 알려줘
```

LLM은 요청을 보고 다음처럼 판단할 수 있습니다.

```text
Tool: get_equipment_history
Argument: equipment_name = "Robot-01"
```

중요한 점은 **LLM이 실제 함수를 실행하는 것은 아니라는 것**입니다.

```text
LLM
= 어떤 Tool을 사용할지 결정

Application
= 실제 Tool을 실행
```

따라서 Tool Calling의 핵심 질문은 다음입니다.

> **무엇을 실행할까?**

---

## 2. Agent (에이전트)

`Agent (에이전트)`는 목표를 달성하기 위해 현재 상황과 실행 결과를 바탕으로 **다음 행동을 결정하는 시스템**입니다.

단순 Tool Calling과 비교하면 차이가 더 잘 보입니다.

```text
단순 Tool Calling
User → LLM → Tool → Answer
```

Agent는 한 번의 Tool 실행으로 끝날 필요가 없습니다.

```text
Agent
User
→ LLM
→ Tool A
→ Result
→ LLM 재판단
→ Tool B
→ Result
→ Final Answer
```

즉 Agent의 핵심은 Tool 개수가 아니라 **실행 결과를 보고 다음 행동을 다시 결정할 수 있는가**에 있습니다.

---

## 3. Agent Loop (에이전트 반복 루프)

`Agent Loop (에이전트 반복 루프)`는 Agent가 판단과 행동을 반복할 수 있게 만드는 구조입니다.

가장 단순하게 표현하면 다음과 같습니다.

```text
판단
→ 행동
→ 결과 관찰
→ 다시 판단
```

조금 더 구체적으로 보면:

```text
LLM 판단
↓
Tool Call 있음?
├─ Yes → Tool 실행 → Result 저장 → 다시 LLM
└─ No  → Final Answer → 종료
```

개념적으로는 다음과 같은 코드로 표현할 수 있습니다.

```python
while True:
    response = llm(state)

    if response.has_tool_call:
        result = execute_tool(response.tool_call)
        state.append(result)
        continue

    return response.text
```

Agent Loop의 핵심 질문은 다음입니다.

> **다음에는 무엇을 할까?**

---

## 4. State (상태)

`State (상태)`는 Agent가 현재 작업을 수행하면서 **보유하고 있는 정보**입니다.

Agent가 여러 단계를 거치려면 이전 행동과 결과를 기억해야 합니다.

예를 들어:

```text
User:
모터 과열과 비슷한 장애를 찾아줘

Model:
search_incidents 호출

Tool Result:
incident_id = 4

Model:
get_incident(incident_id=4) 호출
```

두 번째 판단을 하려면 첫 번째 Tool 결과가 남아 있어야 합니다.

State에는 보통 다음과 같은 정보가 들어갈 수 있습니다.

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

State의 핵심 질문은 다음입니다.

> **지금 무엇을 알고 있는가?**

---

## 5. Agent Step (에이전트 단계)

`Agent Step (에이전트 단계)`은 Agent가 수행한 **한 번의 행동 단위**입니다.

예를 들면:

```text
Step 1
search_incidents

Step 2
get_incident
```

각 Step에는 다음과 같은 정보를 기록할 수 있습니다.

```text
step
command/tool
arguments
result
success
error
```

Agent Step은 실행 과정을 잘게 나누어 이해하고 추적하기 위한 기본 단위입니다.

---

## 6. Execution Trace (실행 추적)

`Execution Trace (실행 추적)`는 Agent가 지금까지 수행한 행동을 순서대로 남긴 기록입니다.

예:

```text
Step 1: search_incidents(query="모터 과열")
        success=true

Step 2: get_incident(incident_id=4)
        success=true
```

State와 Trace는 비슷해 보이지만 역할이 다릅니다.

```text
State
= 현재 Agent가 가지고 있는 상태

Trace
= Agent가 지금까지 지나온 실행 경로
```

Execution Trace의 핵심 질문은 다음입니다.

> **지금까지 무엇을 했는가?**

Trace는 나중에 다음 기능들의 기반이 됩니다.

- Debugging (디버깅)
- Observability (관측성)
- 실패 분석
- Agent Activity UI
- 감사 및 실행 근거 확인

---

## 7. Termination Condition (종료 조건)

Agent Loop는 반복 구조이기 때문에 **언제 멈출 것인지**도 정의해야 합니다.

이를 `Termination Condition (종료 조건)`이라고 볼 수 있습니다.

대표적인 정상 종료 조건은 다음과 같습니다.

```text
LLM이 Tool Call 없이 Final Answer를 반환
```

하지만 실패로 종료할 수도 있습니다.

```text
max_steps 초과
Tool 실행 실패
잘못된 Tool
잘못된 Argument
LLM 호출 실패
```

이를 구조적으로 표현하면:

```text
status = completed
termination_reason = final_answer
```

또는:

```text
status = failed
termination_reason = max_steps_exceeded
```

처럼 관리할 수 있습니다.

Termination Condition의 핵심 질문은 다음입니다.

> **언제 멈출까?**

---

## 8. max_steps는 왜 필요한가?

Agent는 반복 구조이기 때문에 잘못된 판단이 계속 이어질 가능성도 있습니다.

예를 들면:

```text
Tool A
→ Tool B
→ Tool A
→ Tool B
→ ...
```

이를 막기 위해 `max_steps` 같은 제한을 둡니다.

```text
max_steps = 5
```

이면 최대 다섯 번까지만 행동하도록 제한할 수 있습니다.

`max_steps`는 단순 옵션이 아니라 **무한 반복과 불필요한 비용을 막는 Guardrail (가드레일, 안전장치)** 역할을 합니다.

---

## 9. Tool Calling과 Agent Loop의 차이

가장 헷갈리는 두 개념입니다.

| 개념 | 핵심 역할 | 핵심 질문 |
|---|---|---|
| Tool Calling | Tool과 Argument 선택 | 무엇을 실행할까? |
| Agent Loop | 실행 결과를 보고 다음 행동 재판단 | 다음에는 무엇을 할까? |

한 문장으로 줄이면:

```text
Tool Calling
= 행동 하나를 선택하는 기능

Agent Loop
= 행동 결과를 보고 다음 행동을 다시 선택하는 구조
```

---

## 10. State와 Trace의 차이

이 둘도 자주 헷갈립니다.

| 개념 | 의미 | 예시 |
|---|---|---|
| State | 현재 가지고 있는 정보 | current_step=2, status=running |
| Execution Trace | 지금까지 수행한 기록 | Step1 search → Step2 get |

쉽게 비유하면:

```text
State
= 현재 위치와 현재 상황

Trace
= 지금까지 걸어온 길
```

입니다.

---

## 11. 핵심 개념을 한 표로 정리

| 용어 | 의미 | 기억할 질문 |
|---|---|---|
| Tool Calling | LLM이 Tool과 Argument를 선택 | 무엇을 실행할까? |
| Agent | 목표를 달성하기 위해 다음 행동을 결정하는 시스템 | 목표를 어떻게 달성할까? |
| Agent Loop | 판단 → 행동 → 관찰 → 재판단 반복 | 다음에는 무엇을 할까? |
| State | Agent가 현재 보유한 작업 정보 | 지금 무엇을 알고 있나? |
| Agent Step | 한 번의 행동 단위 | 이번에 무엇을 했나? |
| Execution Trace | 지금까지의 실행 기록 | 지금까지 무엇을 했나? |
| Termination Condition | 실행 종료 판단 기준 | 언제 멈출까? |
| max_steps | 최대 반복 횟수 | 너무 오래 반복하지 않는가? |

---

## 12. 전체 관계 다시 보기

이제 처음 구조를 다시 보면 각 개념의 역할이 보입니다.

```text
User Request
↓
LLM 판단
↓
Tool Calling
무엇을 실행할지 선택
↓
Tool 실행
↓
Tool Result
↓
State 업데이트
현재 정보를 갱신
↓
Execution Trace 기록
지금까지의 행동을 저장
↓
Agent Loop
다음 행동이 필요한지 재판단
↓
Termination Condition
종료 여부 판단
↓
Final Answer
```

이 구조를 이해하면 Multi-Agent, Orchestration, MCP, Memory, Human Approval 같은 다음 개념도 훨씬 연결해서 보기 쉬워집니다.

---

## 한 문장 정리

**AI Agent는 Tool을 단순히 호출하는 LLM이 아니라, State를 유지하면서 Tool 실행 결과를 관찰하고 Agent Loop를 통해 다음 행동을 결정하며, 종료 조건이 만족될 때까지 목표를 수행하는 실행 구조입니다.**

다시 복습할 때는 아래 다섯 문장만 떠올리면 됩니다.

```text
Tool Calling = 무엇을 실행할까?
Agent Loop   = 다음에는 무엇을 할까?
State        = 지금 무엇을 알고 있나?
Trace        = 지금까지 무엇을 했나?
Termination  = 언제 멈출까?
```
