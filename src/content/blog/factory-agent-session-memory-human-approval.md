---
title: "Factory Agent에 Session Memory와 Human Approval을 추가한 과정"
description: "DAY16~17에서 Session Memory, ContextBuilder, Guardrail, Human Approval과 동일 approval_id의 중복 실행 방지 상태 전이를 Factory Agent에 적용한 구현 기록입니다."
publishedAt: 2026-09-02
tags: ["AI", "Agent", "Memory", "Guardrail", "Human Approval", "Architecture", "Factory Agent"]
draft: false
---

DAY15까지 Factory Agent는 현재 산업 데이터와 과거 장애이력을 하나의 Agent Loop에서 조합하는 Agentic RAG 구조까지 확장했습니다.

하지만 실제로 사용하려고 생각해보면 두 가지가 부족했습니다.

첫 번째는 후속 질문을 처리할 수 있는 대화 기억이고, 두 번째는 위험한 Action Tool을 자동 실행하지 않도록 막는 실행 통제였습니다.

그래서 DAY16~17에서는 다음 두 단계를 진행했습니다.

```text
DAY16
Memory & Context

DAY17
Guardrails & Human Approval
```

이번 목표는 Agent의 Tool 선택 능력을 더 늘리는 것이 아니라, **Agent가 상태를 안전하게 이어가고 위험한 행동을 통제할 수 있는 구조를 추가하는 것**이었습니다.

## DAY16: AgentState와 Memory를 분리

기존 `AgentState`에는 이미 `conversation`과 `steps`가 있었습니다.

하지만 이 정보는 한 번의 Agent 실행 동안 사용하는 Execution State에 가깝습니다.

```text
Agent 실행 시작
↓
LLM
↓
Tool Call
↓
Tool Result
↓
AgentStep 기록
↓
Final Answer
↓
실행 종료
```

다음 API 요청까지 자연스럽게 이어지는 Session Memory는 아니었습니다.

예를 들어 첫 번째 요청이:

```text
Robot-01 현재 상태 알려줘
```

이고 다음 요청이:

```text
그럼 과거 장애는?
```

이면 두 번째 요청에서 `그럼`이 Robot-01을 의미한다는 문맥이 필요합니다.

그래서 Memory 계층을 별도로 추가했습니다.

```text
AgentState
= 한 번의 실행 상태

MemoryStore
= 요청과 요청 사이의 대화 기억
```

## Memory Model과 Store

추가한 최소 모델은 다음 역할만 가집니다.

```text
MemoryMessage
├─ role
└─ content

ConversationMemory
├─ session_id
└─ messages
```

저장소도 인터페이스와 구현을 분리했습니다.

```text
MemoryStore
├─ get_messages()
├─ append_message()
└─ clear()

InMemoryMemoryStore
└─ process memory 기반 구현
```

이번 단계에서는 Redis나 DB를 사용하지 않았습니다.

목표가 영속 저장 기술을 붙이는 것이 아니라 **Session Memory와 Agent Execution State의 책임을 분리하는 것**이었기 때문입니다.

## ContextBuilder를 별도 계층으로 분리

Memory를 저장했다고 해서 전체 대화를 그대로 LLM에 전달하지는 않았습니다.

`ContextBuilder`가 최근 메시지만 선택해서 현재 요청과 합칩니다.

```text
MemoryStore
↓
최근 N개 메시지
↓
ContextBuilder
↓
Previous Conversation
+
Current Request
↓
AgentService.run()
```

기본 최근 메시지 제한은 6개로 두었습니다.

실제 Context는 다음과 같은 형태입니다.

```text
Previous Conversation:
User: Robot-01 현재 상태 알려줘
Assistant: Robot-01은 현재 high risk 상태입니다.

Current Request:
그럼 과거 장애는?
```

중요한 점은 이 문자열 조립을 `AgentService` 내부 여러 곳에 흩어놓지 않고 `ContextBuilder`에 모았다는 것입니다.

## AgentService의 역할은 유지

Memory를 추가하면서 기존 Agent Loop를 크게 바꾸지 않았습니다.

구조는 다음처럼 되었습니다.

```text
AgentService.chat()
↓
Memory 조회
↓
ContextBuilder
↓
AgentService.run()
↓
기존 Agent Loop
↓
Final Answer
↓
Memory 저장
```

`run()`은 여전히 Execution Engine이고, `chat()`이 바깥에서 Session Memory를 감싸는 방식입니다.

`session_id`가 없으면 기존 stateless 동작을 유지했습니다.

또한 Memory에는 Tool Raw Result나 AgentStep 전체를 저장하지 않았습니다.

```text
저장
- User Message
- Final Assistant Answer

저장하지 않음
- Tool Raw Result
- AgentStep Trace
```

Trace는 계속 AgentState가 담당합니다.

## DAY16 결과

Session 단위로 이전 대화가 다음 요청 Context에 주입되는 흐름을 테스트했고, 서로 다른 session이 섞이지 않는 것도 확인했습니다.

DAY16 완료 시 전체 테스트는:

```text
130 passed, 1 warning
```

이었습니다.

Git commit:

```text
bdc18b6
feat: add session memory and context builder
```

## DAY17: Tool 실행 전에 Guardrail 추가

Memory 다음으로 다룬 문제는 Action Tool이었습니다.

기존 Tool들은 대부분 Read-only였습니다.

```text
search_incidents
get_incident
get_equipment_status
get_equipment_telemetry
```

이런 Tool은 자동 실행해도 비교적 안전합니다.

하지만 실제 업무 Agent라면 결국 Write/Action Tool이 필요합니다.

학습용으로 `create_maintenance_request` Tool을 추가했습니다.

```text
input
- equipment_id
- reason

output
- request_id
- equipment_id
- reason
- status = created
```

실제 MES나 외부 시스템에는 쓰지 않는 Dummy Tool이지만, 정책상 High Risk Tool로 분류했습니다.

## ToolPolicy와 GuardrailService

Tool마다 다음 정책을 갖도록 만들었습니다.

```text
ToolPolicy
├─ tool_name
├─ risk_level
└─ approval_required
```

현재 정책은 단순합니다.

```text
Read-only Tool
risk = low
approval_required = false

create_maintenance_request
risk = high
approval_required = true
```

`GuardrailService.evaluate()`는 LLM을 사용하지 않고 deterministic rule로 판단합니다.

즉 Tool 실행 안전성 자체를 다시 LLM에게 맡기지 않았습니다.

## allowed_tools와 Guardrail을 합치지 않음

기존 `allowed_tools`도 그대로 유지했습니다.

실행 순서는 다음과 같습니다.

```text
Arguments Validation
↓
Allowed Tool Validation
↓
Guardrail Evaluation
↓
approval_required?
```

이 순서가 중요한 이유는 권한이 없는 Tool이 Approval Request까지 생성해서는 안 되기 때문입니다.

```text
allowed_tools
= Agent 권한

Guardrail
= 자동 실행 정책
```

두 책임을 분리했습니다.

`create_maintenance_request`는 `maintenance_recommendation` Agent에만 허용하고 `incident_analysis`에는 노출하지 않았습니다.

## Human Approval 흐름

Approval이 필요하지 않은 Tool은 기존처럼 바로 실행합니다.

```text
LLM
↓
Read Tool 선택
↓
Guardrail: auto execute
↓
Tool 실행
↓
Function Response
↓
LLM
```

High Risk Tool은 다릅니다.

```text
LLM
↓
create_maintenance_request
↓
Guardrail
↓
approval_required = true
↓
Tool 실행하지 않음
↓
ApprovalRequest 생성
↓
AgentStatus = waiting_approval
```

ApprovalRequest에는 다음 정보가 들어갑니다.

```text
approval_id
tool_name
tool_arguments
status
reason
session_id
```

Approval ID는 학습용으로 `APR-0001` 같은 형태를 사용했습니다.

## Approval API

승인과 거절을 위한 최소 endpoint도 추가했습니다.

```text
POST /agent/approvals/{approval_id}/approve
POST /agent/approvals/{approval_id}/reject
```

Approve 시:

```text
Approval 조회
↓
approved 상태 전환
↓
원래 Tool + Arguments 실행
↓
결과 반환
```

Reject 시:

```text
Approval 조회
↓
rejected 상태 전환
↓
Tool 실행 없음
```

## 구현 후 발견한 중복 실행 문제

첫 구현을 검토하면서 중요한 문제가 하나 발견되었습니다.

동일 `approval_id`로 approve endpoint를 두 번 호출하면 Write Tool이 다시 실행될 가능성이 있었습니다.

Dummy Tool에서는 큰 문제가 아니지만 실제 시스템이라면:

```text
Maintenance Request 중복 생성
설비 Restart 중복 호출
알람 중복 발송
```

같은 문제가 될 수 있습니다.

그래서 후속 수정에서 `EXECUTED` 상태를 추가했습니다.

## Approval에 실행 완료 상태를 추가

최종 상태 전이는 다음과 같습니다.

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

그리고 아래 전이는 차단합니다.

```text
executed → approve
executed → reject
rejected → approve
approved → reject
```

Approve 흐름도 명확하게 했습니다.

```text
store.approve()
↓
execute_tool()
↓
store.mark_executed()
```

동일 Approval ID를 다시 approve하면 `execute_tool()` 이전에 차단됩니다.

테스트에서는 `execute_tool` 호출 횟수를 직접 확인해서:

```text
first approve
call_count == 1

second approve
error
call_count == 1 유지
```

를 검증했습니다.

즉 현재 구현은 **인메모리 ApprovalStore와 정상 approve API 경로를 기준으로 동일 `approval_id`의 중복 실행을 막는 상태 전이**입니다. 분산 트랜잭션 수준의 exactly-once 실행을 보장하는 구조는 아닙니다.

## DAY17 결과

최종 전체 테스트 결과는:

```text
147 passed, 1 warning
```

이었습니다.

주요 commit은 다음 두 개입니다.

```text
d9a15ca
feat: add guardrails and human approval

18ee612
중복 승인 실행 방지 후속 수정
```

## 최종 구조

DAY17까지 완료된 Factory Agent 실행 흐름을 정리하면 다음과 같습니다.

```text
User
↓
Session Memory
↓
ContextBuilder
↓
Agent / LLM
↓
Tool 선택
↓
Arguments Validation
↓
allowed_tools
↓
Guardrail
↓
approval_required?
├─ No
│  ↓
│ Tool 실행
│  ↓
│ Agent Loop 계속
│
└─ Yes
   ↓
 Pending Approval
   ↓
 Human Decision
   ├─ Reject → 종료
   └─ Approve
       ↓
      Tool 실행
       ↓
      Executed
```

DAY16~17을 진행하면서 Agent 기능 자체보다 **상태와 실행 경계를 어디에 둘 것인가**가 훨씬 중요하다는 것을 느꼈습니다.

현재 구조에서는:

```text
AgentState
= 현재 실행 Trace

MemoryStore
= 대화 기억

ApprovalStore
= 보류된 Action 상태

allowed_tools
= Agent 권한

Guardrail
= 자동 실행 정책
```

이 각각 독립된 책임을 가집니다.

다음 DAY18에서는 이 구조가 실제로 얼마나 잘 동작하는지 평가할 예정입니다.

이제부터는 단순히 테스트가 통과했다는 수준을 넘어 Tool 선택 정확도, 승인 필요 Tool 탐지, Unsafe Action 방지율 같은 지표를 만들어 Agent 자체를 평가해보려고 합니다.
