---
title: "Single Agent를 Multi-Agent Orchestration으로 확장한 과정"
description: "Factory Agent의 Single Agent 구조를 AgentDefinition, Tool Boundary, Rule-based Routing, Execution Plan, Sequential Multi-Agent Execution으로 확장한 과정을 정리합니다."
publishedAt: 2026-08-27
tags: ["AI", "Agent", "Multi-Agent", "Orchestration", "Architecture", "Factory Agent"]
draft: false
---

DAY9까지 Factory Agent는 하나의 Agent가 Tool을 선택하고, 실행 결과를 관찰한 뒤 다음 행동을 다시 결정하는 구조였습니다.

```text
User
↓
Single Agent
↓
Tool Calling
↓
Tool Result
↓
Agent Loop
↓
Final Answer
```

이 구조는 동작했지만 앞으로 매뉴얼 검색, 유지보수 추천, 보고서 작성까지 한 Agent가 모두 담당하게 되면 역할과 Tool 권한이 점점 복잡해질 가능성이 있었습니다.

그래서 DAY10과 DAY11에서는 Single Agent를 **Multi-Agent + Orchestration 구조**로 확장했습니다.

## 먼저 Agent 역할을 분리했다

처음부터 Agent 간 호출을 만들지는 않았습니다.

먼저 다음 네 역할을 정의했습니다.

```text
Incident Analysis Agent
Knowledge Search Agent
Maintenance Recommendation Agent
Report Agent
```

각 Agent는 `AgentDefinition`이라는 공통 구조를 사용합니다.

```python
class AgentDefinition(BaseModel):
    name: str
    description: str
    system_instruction: str
    allowed_tools: list[str]
```

핵심은 Agent마다 실행 코드를 복사하지 않은 것입니다.

기존 `AgentService`의 Loop를 `run(...)` 형태로 일반화하고 AgentDefinition만 주입하도록 바꿨습니다.

```text
AgentDefinition
      ↓
AgentService.run()
      ↓
Shared Agent Loop
      ↓
AgentState / AgentStep
```

기존 `/agent/chat`은 그대로 유지했고, 내부적으로 기본 `Incident Analysis Agent`를 실행하도록 해서 backward compatibility도 유지했습니다.

## Agent별 Tool 권한을 분리했다

Agent마다 필요한 Tool만 사용할 수 있게 했습니다.

### Incident Analysis Agent

```text
search_incidents
get_incident
get_equipment_incidents
```

### Knowledge Search Agent

```text
[]
```

아직 Manual/SOP Tool이 없기 때문에 없는 기능을 가짜로 만들지 않았습니다.

### Maintenance Recommendation Agent

```text
search_incidents
get_incident
```

### Report Agent

```text
[]
```

Report Agent는 이미 만들어진 분석 결과를 정리하는 역할이므로 Incident DB Tool을 직접 사용하지 않도록 했습니다.

## Tool Boundary 구현 중 발견한 버그

이번 단계에서 가장 기억에 남은 문제는 빈 `allowed_tools` 처리였습니다.

처음 구현은 다음과 비슷했습니다.

```python
selected_tools = set(
    allowed_tools or registry.keys()
)
```

겉보기에는 자연스러웠지만 문제가 있었습니다.

Python에서 빈 리스트 `[]`는 False로 평가됩니다.

따라서 Report Agent처럼 다음 설정을 넣어도:

```python
allowed_tools = []
```

실제로는:

```text
[]
→ False
→ registry.keys()
→ 모든 Tool Schema 노출
```

이 되어버렸습니다.

Runtime Allowlist에서 실제 실행은 차단하고 있었기 때문에 완전히 권한이 뚫린 것은 아니었습니다.

하지만 설계 의도는 "Report Agent에게 Incident Tool을 아예 보여주지 않는다"였기 때문에 수정이 필요했습니다.

최종적으로 `None`과 빈 리스트를 분리했습니다.

```python
if allowed_tools is None:
    selected_tools = set(registry.keys())
else:
    selected_tools = set(allowed_tools)
```

의미도 명확해졌습니다.

```text
None
= 기존 호환성을 위해 모든 Tool

[]
= 명시적으로 Tool 없음
```

그리고 Tool 권한은 두 단계에서 확인하도록 했습니다.

```text
1차
LLM에게 허용된 Tool Schema만 전달

2차
Runtime에서도 allowed_tools 재검증
```

이 경험을 통해 **Defense in Depth(다층 방어)** 를 Agent Tool 설계에도 적용할 수 있다는 점을 이해했습니다.

## Multi-Agent를 만들었다고 Orchestration이 끝난 것은 아니었다

DAY10에서 Agent를 나누고 나니 다음 문제가 생겼습니다.

```text
사용자:
"Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘"
```

이 요청은 하나의 Agent만 선택하면 충분하지 않습니다.

필요한 역할은 두 개입니다.

```text
Incident Analysis
Maintenance Recommendation
```

그래서 DAY11에서는 `AgentOrchestrator`를 확장했습니다.

처음에는 기존 `select_agent()`를 유지하면서 단일 Agent Routing을 지원했습니다.

그리고 복합 요청을 위해 `build_execution_plan()`을 추가했습니다.

## AgentExecutionPlan

Execution Plan은 어떤 Agent들이 어떤 순서로 실행될지 명시합니다.

구조는 다음과 같습니다.

```text
AgentExecutionPlan
├─ agents
├─ primary_agent
├─ steps
└─ total_steps
```

각 Step에는 다음 정보가 있습니다.

```text
step
agent_name
depends_on
```

Intent Detection은 현재 단순한 Keyword Rule 기반으로 구현했습니다.

예를 들어:

```text
"장애", "원인", "고장"
→ incident_analysis

"매뉴얼", "SOP"
→ knowledge_search

"정비", "예방 정비"
→ maintenance_recommendation

"보고서", "정리해줘"
→ report
```

복합 요청에서는 중복 Intent를 제거하고 정해진 실행 순서로 정렬합니다.

```text
Incident Analysis
→ Knowledge Search
→ Maintenance Recommendation
→ Report
```

## 실제로 여러 Agent를 순차 실행했다

Planning만으로는 Multi-Agent 실행이 아닙니다.

그래서 `run_execution_plan()`을 추가했습니다.

실행 흐름은 다음과 같습니다.

```text
User Message
↓
build_execution_plan()
↓
Agent 1 실행
↓
결과 저장
↓
Agent 2 입력에 이전 결과 전달
↓
Agent 2 실행
↓
...
↓
마지막 Agent Output
```

실제 코드에서는 기존 `AgentService.run()`을 그대로 재사용했습니다.

Agent별 Loop를 새로 만들지 않았습니다.

## 이전 Agent 결과를 다음 Agent에게 전달하기

Multi-Agent에서 중요한 부분은 앞 Agent의 결과가 다음 Agent에게 전달되는 것입니다.

두 번째 Agent부터는 다음 형태의 입력을 생성했습니다.

```text
Original User Request:
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘

Previous Agent Results (reference context):

[incident_analysis]
...분석 결과...
```

세 번째 Agent가 있다면 앞의 결과들이 계속 누적됩니다.

```text
Original User Request
+
[incident_analysis]
+
[knowledge_search]
↓
Maintenance Recommendation Agent
```

이를 통해 각 Agent가 완전히 독립적으로 같은 요청을 다시 해석하는 것이 아니라, 앞 단계의 결과를 참고해서 다음 작업을 수행할 수 있게 했습니다.

## 실제 실행 예시

입력:

```text
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘
```

Execution Plan:

```text
1. incident_analysis
2. maintenance_recommendation
```

실행:

```text
incident_analysis
↓
분석 결과 누적
↓
maintenance_recommendation
↓
final_output
```

현재 `final_output`은 마지막 Agent의 output을 그대로 사용합니다.

별도의 Final Synthesis Agent는 아직 만들지 않았습니다.

실제 품질 평가에서 마지막 결과가 앞 단계 정보를 누락하거나 여러 Agent의 결과를 제대로 합치지 못하는 문제가 확인될 때 추가하는 것이 더 합리적이라고 판단했습니다.

## 테스트 수가 83개까지 늘었다

DAY9 기준 전체 테스트는 41개였습니다.

Multi-Agent Foundation과 Orchestration을 거치면서 테스트는 다음까지 늘었습니다.

```text
83 passed
2 warnings
```

추가 검증 항목에는 다음이 포함됐습니다.

- Agent Definition 설정
- Agent별 allowed_tools
- 빈 allowed_tools Tool Schema 차단
- Single Agent Routing
- 복합 Intent Detection
- Execution Plan 생성
- 중복 Intent 제거
- Agent 실행 순서
- Previous Result Propagation
- Original Message Preservation
- 3개 Agent 결과 누적
- 4개 Agent 전체 실행
- final_output 검증
- 기존 Agent 기능 Regression 검증

## DAY9와 지금 구조 비교

### DAY9

```text
User
↓
Single Agent
↓
Agent Loop
↓
Tool Calling
```

### DAY10~11

```text
User
↓
Orchestrator
↓
Execution Plan
↓
Agent 1
↓
Agent 2
↓
Agent 3
↓
Tool Calling / Agent Loop
```

Agent 내부 실행 구조를 버린 것이 아니라 그 위에 Orchestration 계층을 하나 더 만든 것입니다.

## 현재 구조의 한계

아직 완성된 Multi-Agent 시스템은 아닙니다.

첫째, Routing이 Keyword Rule 기반입니다.

둘째, Knowledge Search Agent에는 실제 Manual/SOP Tool이 없습니다.

셋째, Maintenance 전용 데이터와 Tool도 아직 없습니다.

넷째, 최종 결과는 마지막 Agent Output을 그대로 사용합니다.

하지만 지금 단계의 목적은 모든 기능을 완성하는 것이 아니라 **역할 분리 → 실행 계획 → 순차 실행 → Context 전달**의 기본 구조를 만드는 것이었습니다.

## 이번 단계에서 이해한 점

이번 구현을 통해 Tool Calling과 Orchestration의 차이가 더 명확해졌습니다.

```text
Tool Calling
= Agent 내부에서 어떤 Tool을 사용할지 선택

Orchestration
= 시스템 수준에서 어떤 Agent를 어떤 순서로 실행할지 결정
```

그리고 Multi-Agent에서 중요한 것은 Agent 개수 자체가 아니라 다음 세 가지라는 것도 확인했습니다.

```text
역할 경계
Tool 권한 경계
Agent 간 Context 전달
```

다음 단계에서는 이 내부 Tool 구조를 **MCP(Model Context Protocol)** 로 확장해 Tool을 표준 인터페이스로 제공하고 발견하는 방식을 학습할 예정입니다.
