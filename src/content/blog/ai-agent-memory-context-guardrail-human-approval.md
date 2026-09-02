---
title: "AI Agent의 Memory와 Guardrail은 왜 필요할까? Context와 Human Approval까지 이해하기"
description: "AI Agent에서 Context와 Memory의 차이, Tool 권한과 Guardrail의 역할, 위험한 Action Tool에 Human Approval이 필요한 이유를 Factory Agent 학습 흐름으로 정리했습니다."
publishedAt: 2026-09-02
tags: ["Concept", "AI", "Agent", "Memory", "Context", "Guardrail", "Human Approval", "Factory Agent"]
draft: false
---

Agent가 Tool을 선택해서 실행할 수 있게 되면 처음에는 꽤 똑똑해 보입니다.

사용자의 질문을 보고 필요한 Tool을 고르고, 결과를 확인한 뒤 추가 Tool을 호출하고, 마지막에 답변까지 만들 수 있기 때문입니다.

하지만 Agent를 계속 확장하다 보니 두 가지 문제가 생겼습니다.

첫 번째는 **이전 대화를 얼마나 기억해야 하는가**이고, 두 번째는 **LLM이 선택한 행동을 어디까지 자동 실행해도 되는가**였습니다.

DAY16~17에서는 이 두 문제를 각각 Memory & Context, Guardrail & Human Approval로 나눠서 공부했습니다.

## Context와 Memory는 같은 것이 아니다

처음에는 둘 다 '기억'처럼 느껴졌습니다.

예를 들어 사용자가 이렇게 질문했다고 해보겠습니다.

```text
User:
Robot-01 현재 상태 알려줘

Assistant:
Robot-01은 현재 high risk 상태입니다.
```

그리고 바로 이어서:

```text
User:
그럼 과거 장애는?
```

이라고 물으면 Agent는 `그럼`이 Robot-01을 의미한다는 것을 알아야 합니다.

이때 LLM이 현재 판단에 사용하는 정보가 **Context**입니다.

```text
Previous Conversation
+
Current Request
+
현재 Tool 결과
↓
LLM 판단
```

반면 요청이 끝난 뒤에도 다음 요청에서 다시 쓰기 위해 대화를 저장해두는 것이 **Memory**입니다.

정리하면 다음과 같습니다.

```text
Context
= 지금 LLM에게 보여주는 정보

Memory
= 나중 Context로 사용하기 위해 저장한 정보
```

이 차이를 구분하고 나니 AgentState와 MemoryStore의 역할도 자연스럽게 나뉘었습니다.

```text
AgentState
= 한 번의 Agent 실행 상태

MemoryStore
= 여러 요청 사이에 유지되는 대화 기억
```

## 모든 대화를 Context에 넣으면 안 된다

Memory가 있다고 해서 지금까지의 모든 대화를 매번 LLM에 넣는 것도 좋은 방식은 아닙니다.

대화가 길어질수록:

```text
Context 증가
↓
Token 증가
↓
비용 증가
↓
응답 속도 저하
↓
불필요한 과거 정보까지 판단에 개입
```

할 수 있기 때문입니다.

그래서 DAY16에서는 가장 단순한 방식으로 최근 메시지 일부만 Context에 넣는 구조를 사용했습니다.

```text
MemoryStore
↓
최근 N개 Message
↓
ContextBuilder
↓
Current Request와 결합
↓
Agent
```

장기 Memory나 Vector Memory까지 바로 가지 않고, 먼저 **Conversation Memory와 Execution State를 분리하는 것**에 집중했습니다.

## Agent가 똑똑해지면 더 위험해질 수도 있다

DAY15까지는 대부분 조회 Tool이었습니다.

```text
get_equipment_status
get_equipment_telemetry
search_incidents
get_incident
```

이런 Tool은 데이터를 읽기만 하므로 자동 실행 위험이 상대적으로 낮습니다.

하지만 실제 Agent 시스템은 결국 Action Tool로 확장될 가능성이 큽니다.

예를 들면:

```text
create_maintenance_request
restart_equipment
change_machine_parameter
send_alarm
```

같은 Tool입니다.

여기서 중요한 사실은:

> LLM이 Tool을 선택했다고 해서 그 Tool을 바로 실행해도 된다는 뜻은 아니다.

라는 점입니다.

## allowed_tools와 Guardrail의 차이

Factory Agent에는 이미 Agent별 `allowed_tools`가 있었습니다.

이 구조의 질문은 단순합니다.

```text
이 Agent가 이 Tool을 사용할 권한이 있는가?
```

즉 Authorization에 가깝습니다.

하지만 어떤 Tool을 사용할 권한이 있다고 해서 항상 자동 실행해도 안전한 것은 아닙니다.

그래서 Guardrail은 다른 질문을 합니다.

```text
이 Tool을 지금 자동 실행해도 안전한가?
```

예를 들어 Maintenance Agent가 `create_maintenance_request`를 사용할 권한은 있을 수 있습니다.

하지만 실제 Write/Action Tool이기 때문에 사람 승인을 요구하도록 정책을 둘 수 있습니다.

```text
allowed_tools
= 사용 권한

Guardrail
= 실행 안전성 정책
```

이 둘을 합치지 않는 것이 중요했습니다.

## Tool별 Risk Policy

DAY17에서는 Tool마다 Risk Level과 Approval 필요 여부를 분리해서 생각했습니다.

예:

```text
search_incidents
risk = low
approval_required = false

get_equipment_status
risk = low
approval_required = false

create_maintenance_request
risk = high
approval_required = true
```

여기서 실제 자동 실행 여부를 결정하는 것은 단순히 `high`라는 이름보다 `approval_required` 정책입니다.

```text
risk_level
= 위험도를 설명하는 정보

approval_required
= 실제 실행 제어 정책
```

입니다.

## Human Approval이 들어간 Agent 흐름

기존 Agent Loop는 다음과 같았습니다.

```text
LLM
↓
Function Call
↓
Tool 실행
↓
Tool Result
↓
LLM 재판단
```

DAY17 이후에는 중간에 Guardrail이 들어갑니다.

```text
LLM
↓
Function Call
↓
Arguments Validation
↓
Allowed Tool Validation
↓
Guardrail
↓
approval_required?
├─ No  → Tool 실행
└─ Yes → Pending Approval
```

승인이 필요한 Tool은 실행 전에 멈춥니다.

```text
Pending
↓
Human Approve
↓
Tool 실행
```

거절하면 실행하지 않습니다.

```text
Pending
↓
Human Reject
↓
종료
```

이 구조에서 가장 중요한 점은 **Approval이 Tool 실행 후가 아니라 실행 전에 위치해야 한다**는 것입니다.

## Prompt만으로 안전성을 보장하면 안 된다

처음에는 System Prompt에:

```text
위험한 Tool은 사람 승인 없이 실행하지 마세요.
```

라고 적으면 되지 않을까 생각할 수도 있습니다.

하지만 이것만으로는 부족합니다.

LLM은 확률적으로 판단하고 잘못된 Function Call을 생성할 수 있습니다.

그래서 실제 안전 경계는 Application Code에도 있어야 합니다.

```text
Prompt Policy
+
Application-level Guardrail
+
Human Approval
```

즉 Defense in Depth 구조입니다.

## Approval도 상태가 필요하다

사람 승인을 받는 구조를 만들고 보니 또 하나 중요한 문제가 생겼습니다.

동일 Approval ID를 두 번 승인하면 어떻게 될까요?

Write Tool이 두 번 실행될 수 있습니다.

예를 들어:

```text
APR-0001
↓
Approve
↓
Maintenance Request 생성

APR-0001
↓
Approve 다시 호출
↓
Maintenance Request 또 생성
```

실제 시스템에서는 심각한 문제가 될 수 있습니다.

그래서 Approval을 단순 boolean이 아니라 상태 전이로 관리하는 이유가 생겼습니다.

```text
pending
→ approved
→ executed
```

또는:

```text
pending
→ rejected
```

그리고 이미 `executed`된 Approval은 다시 승인할 수 없어야 합니다.

이 구조는 Approval을 사실상 **one-shot execution token**처럼 동작하게 만듭니다.

## DAY16~17에서 가장 크게 배운 것

이번 학습 전에는 Agent가 똑똑하게 Tool을 고르는 것이 가장 중요하다고 생각했습니다.

하지만 실제로는 그보다 주변 구조가 더 중요했습니다.

```text
Memory
= 무엇을 기억할 것인가

ContextBuilder
= 무엇을 지금 LLM에게 보여줄 것인가

allowed_tools
= 어떤 Tool 사용 권한을 줄 것인가

Guardrail
= 자동 실행해도 되는가

Human Approval
= 위험한 행동의 최종 실행 권한
```

Agent는 스스로 모든 것을 결정하는 프로그램이라기보다, **정해진 실행 경계 안에서 LLM이 다음 행동을 선택하는 구조**에 더 가깝다는 생각이 들었습니다.

그리고 Agent의 기능이 강해질수록 더 많은 권한을 무작정 주는 것이 아니라, 오히려 더 명확한 Memory 정책과 실행 통제가 필요하다는 점도 확인했습니다.

다음 단계에서는 이제 이 Agent가 실제로 얼마나 잘 동작하는지를 감으로 판단하지 않고, 테스트셋과 지표를 이용해 평가해볼 예정입니다.
