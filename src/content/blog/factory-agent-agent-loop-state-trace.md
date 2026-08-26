---
title: "Tool Calling을 Multi-step Agent Loop로 확장한 과정"
description: "Factory Agent에서 single-step Tool Calling을 반복 가능한 Agent Loop로 확장하고 AgentState, Execution Trace, 종료 사유를 추가한 개발 기록입니다."
publishedAt: 2026-08-26
tags: ["AI", "Agent", "Agent Loop", "State", "Execution Trace", "Factory Agent", "Development"]
draft: false
---

DAY7에서 Tool Calling을 구현했지만 한 가지 한계가 남았습니다.

> **첫 번째 Tool 결과를 보고 다음 Tool을 다시 선택하게 하려면 어떻게 해야 할까?**

이 문제를 해결하기 위해 DAY8에서는 `Agent Loop (에이전트 반복 루프)`를 만들고, DAY9에서는 `State (상태)`와 `Execution Trace (실행 추적)`를 추가했습니다.

## single-step Tool Calling의 한계

DAY7 구조는 다음과 같았습니다.

```text
User
→ LLM
→ Tool
→ Result
→ LLM Answer
```

한 번의 Tool 호출로 충분한 요청에는 문제가 없습니다.

하지만 다음 요청은 두 단계가 필요합니다.

```text
모터가 너무 뜨거워졌어.
유사 장애를 찾은 다음
가장 관련 있는 장애이력의 상세 원인과 조치를 확인해줘.
```

필요한 흐름은:

```text
search_incidents
↓
검색 결과 확인
↓
get_incident
↓
최종 답변
```

입니다.

## Agent Loop를 만들었다

AgentService에서는 LLM 응답에 Tool Call이 있으면 실행한 뒤 그 결과를 Conversation에 추가하고 다시 LLM을 호출하도록 했습니다.

개념적으로는 다음 구조입니다.

```python
while current_step < max_steps:
    response = llm(conversation)

    if not response.has_tool_call:
        return final_answer

    result = execute_tool(response.tool_call)
    conversation.append(result)
```

핵심은 반복 자체가 아니라 **Tool Result가 다음 판단의 입력이 된다는 것**입니다.

## 실제 Gemini에서 2-step을 확인했다

수동 테스트에서 실제로 다음 실행 순서가 확인됐습니다.

```text
Step 1
search_incidents(query="모터 과열")
↓
incident_id 확인

Step 2
get_incident(incident_id=4)
↓
Final Answer
```

첫 번째 검색 결과에서 얻은 `incident_id`를 모델이 다음 Tool의 Argument로 사용했습니다.

이 동작을 확인하면서 single-step Tool Calling과 Agent Loop의 차이가 명확해졌습니다.

## ToolCallingService를 재사용했다

Agent용 Tool 실행 로직을 새로 복사하지 않았습니다.

기존 DAY7의 ToolCallingService에서 다음 기능을 재사용할 수 있도록 공개 메서드로 정리했습니다.

```text
build_generation_config
validate_tool_call
execute_tool
```

그래서 AgentService는 Tool 실행 방법보다 **반복과 상태 관리**에 집중하도록 했습니다.

## max_steps를 넣었다

Agent Loop는 반복 구조이므로 잘못된 모델 응답이 계속 Tool을 호출하면 무한 루프가 생길 수 있습니다.

그래서 최대 실행 횟수를 두었습니다.

```text
max_steps = 5
```

이는 단순한 옵션이 아니라 실행을 제한하는 기본 Guardrail 역할을 합니다.

## DAY9에서 AgentState를 명시적으로 만들었다

Agent Loop가 동작하고 나니 다음 질문이 생겼습니다.

```text
지금 몇 번째 Step인가?
Agent가 완료됐나 실패했나?
왜 종료됐나?
어떤 Tool이 실패했나?
```

이를 관리하기 위해 `AgentState`를 만들었습니다.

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

Status는 다음 세 가지입니다.

```text
running
completed
failed
```

## 종료 이유도 따로 기록했다

단순히 성공/실패만 보면 원인을 알기 어렵습니다.

그래서 `Termination Reason (종료 사유)`을 분리했습니다.

```text
final_answer
max_steps_exceeded
tool_error
invalid_tool
invalid_arguments
llm_error
```

예를 들어 정상 완료라면:

```text
status = completed
termination_reason = final_answer
```

최대 Step 초과라면:

```text
status = failed
termination_reason = max_steps_exceeded
```

형태로 남길 수 있습니다.

## Execution Trace를 추가했다

각 Tool 실행을 `AgentStep`으로 기록했습니다.

```text
step
tool_called
tool_arguments
tool_result
success
error
```

실제 응답에서 다음과 같은 흐름을 확인할 수 있습니다.

```text
Step 1 search_incidents success=true
Step 2 get_incident success=true
```

이 데이터는 이후 Agent Activity UI, Observability, 실패 분석의 기반으로 사용할 수 있습니다.

## Gemini 호환성 문제도 있었다

Function Response를 Conversation에 다시 넣는 과정에서 `role="tool"`이 현재 사용한 Gemini 모델에서 거부되는 문제가 있었습니다.

그래서 Gemini 호환 방식에 맞춰 Function Response Content의 role을 `user`로 처리했습니다.

이 과정에서 Agent 로직 문제와 모델/API 스펙 문제를 구분해서 보는 것도 중요했습니다.

## 테스트 결과

DAY8 Agent Loop까지 구현한 결과:

```text
39 passed
2 warnings
```

DAY9 State와 Trace까지 추가한 결과:

```text
41 passed
2 warnings
```

새 테스트에는 다음 경우를 포함했습니다.

- Tool 1회 후 완료
- Tool 2회 후 완료
- Tool 없이 바로 답변
- invalid tool
- invalid arguments
- max_steps 초과
- Tool 실행 실패
- 실패 State 보존

## 구현하면서 이해한 차이

직접 구현한 뒤에는 구조를 다음처럼 구분하게 됐습니다.

```text
Tool Calling
= 어떤 Tool을 사용할지 선택

Agent Loop
= Tool 결과를 보고 다음 행동을 다시 선택

State
= 지금 Agent가 어떤 상태인지 관리

Execution Trace
= 지금까지 실제로 무엇을 했는지 기록
```

Agent의 최소 구조도 다음처럼 이해하게 됐습니다.

```text
LLM + Tool + Loop + State
```

## 다음 단계

한 Agent 안에서 반복 실행이 가능해졌지만 역할이 계속 늘어나면 하나의 Agent가 모든 책임과 Tool을 가지게 됩니다.

그래서 다음 단계에서는 Incident Analysis, Knowledge Search, Maintenance Recommendation, Report 같은 책임을 역할별 Agent로 분리하는 Multi-Agent 구조를 학습할 예정입니다.

## 정리

DAY8~9는 Factory Agent가 "Tool을 쓸 수 있는 LLM"에서 **실행 결과를 관찰하고 다음 행동을 결정하며 그 과정을 추적할 수 있는 Agent**로 바뀐 단계였습니다.

가장 중요한 실행 흐름은 다음 하나입니다.

```text
search_incidents
→ result 관찰
→ get_incident
→ final answer
```

그리고 이 반복을 통제하고 설명 가능하게 만든 것이 `State`, `max_steps`, `Termination Reason`, `Execution Trace`였습니다.
