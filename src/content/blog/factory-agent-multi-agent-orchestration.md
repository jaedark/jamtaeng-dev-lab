---
title: "Single Agent를 Multi-Agent Orchestration으로 확장한 과정"
description: "Factory Agent의 Single Agent 구조를 AgentDefinition, Tool Boundary, rule-based routing, execution plan, sequential execution, context propagation 구조로 확장한 DAY10~11 개발 기록입니다."
publishedAt: 2026-08-27
tags: ["AI", "Agent", "Multi-Agent", "Orchestration", "Architecture", "Factory Agent"]
draft: false
---

DAY9까지 Factory Agent는 하나의 Agent가 Tool을 선택하고, Tool 결과를 관찰한 뒤 다음 행동을 다시 결정하는 구조였습니다.

```text
User
↓
Agent
↓
Tool Calling
↓
Tool Result
↓
Agent 재판단
↓
Answer
```

이 구조만으로도 `search_incidents → get_incident → final answer` 같은 Multi-step 실행은 가능했습니다.

하지만 앞으로 Manual 검색, 유지보수 추천, 보고서 생성까지 같은 Agent에 넣기 시작하면 책임과 Tool 권한이 너무 커질 것이라고 판단했습니다.

그래서 DAY10~11에서는 기존 Agent Loop를 버리지 않고, **역할을 분리한 Multi-Agent 구조와 그 Agent들을 순서대로 실행하는 Orchestration 구조**로 확장했습니다.

## 출발점: Single Agent의 책임이 너무 커질 수 있다

초기 Agent의 Tool은 세 개뿐이었습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

하지만 프로젝트 계획상 앞으로 다음 기능들이 추가될 예정입니다.

```text
Equipment Status
Telemetry
Alarm
Manual / SOP Search
Maintenance History
Report Generation
```

하나의 Agent가 모든 역할과 Tool을 가지면 다음 문제가 예상됐습니다.

- System Instruction이 계속 커짐
- Tool 선택지가 증가함
- Agent별 책임이 모호해짐
- 권한 제어가 어려워짐
- 테스트 범위가 지나치게 커짐

그래서 먼저 “Agent를 어떻게 나눌 것인가?”부터 설계했습니다.

## DAY10: AgentDefinition으로 역할과 권한 분리

공통 설정 구조를 `AgentDefinition`으로 만들었습니다.

```python
class AgentDefinition(BaseModel):
    name: str
    description: str
    system_instruction: str
    allowed_tools: list[str]
```

Agent별 차이는 실행 코드가 아니라 이 Definition에 담습니다.

구성한 Agent는 네 개입니다.

### Incident Analysis Agent

역할:

- 장애 증상 분석
- 유사 장애 검색
- 특정 장애 상세 조회
- 설비별 장애이력 조회

Allowed Tools:

```text
search_incidents
get_incident
get_equipment_incidents
```

### Knowledge Search Agent

향후 Manual / SOP / Knowledge 검색을 담당할 확장 포인트입니다.

현재 실제 Knowledge Tool이 없기 때문에 가짜 Tool을 만들지 않았습니다.

```text
allowed_tools = []
```

### Maintenance Recommendation Agent

현재 보유한 Incident의 Cause / Action / Result를 근거로 유지보수 조치를 추천합니다.

```text
search_incidents
get_incident
```

### Report Agent

이미 만들어진 분석 결과를 사람이 읽기 좋은 형태로 정리합니다.

DB를 다시 검색하는 역할이 아니므로 Tool을 주지 않았습니다.

```text
allowed_tools = []
```

## Agent Loop는 복사하지 않았다

Multi-Agent를 만든다고 해서 Agent마다 별도 Loop를 만들면 코드가 바로 중복됩니다.

피하고 싶었던 구조는 다음과 같습니다.

```text
IncidentAgent
→ while loop

KnowledgeAgent
→ while loop

MaintenanceAgent
→ while loop

ReportAgent
→ while loop
```

대신 기존 `AgentService`의 Loop를 일반화했습니다.

```text
AgentDefinition
↓
AgentService.run(...)
↓
Shared Agent Loop
↓
AgentState / AgentStep
↓
Tool Execution
```

기존 `/agent/chat`의 동작도 유지했습니다.

```python
AgentService.chat(...)
```

는 내부적으로 기본 `INCIDENT_ANALYSIS_AGENT`를 사용하도록 해 이전 API와 테스트를 깨뜨리지 않았습니다.

## Tool 권한을 LLM과 Runtime에서 두 번 제한

Agent별로 `allowed_tools`를 만들었기 때문에 LLM에게 전달하는 Tool Schema도 해당 목록으로 필터링했습니다.

```text
AgentDefinition.allowed_tools
↓
Tool Schema Filtering
↓
LLM
```

그리고 LLM이 Tool 호출을 요청한 뒤에도 Runtime에서 다시 검사합니다.

```text
Function Call
↓
Tool Registry Validation
↓
Agent Allowed Tool Validation
↓
Tool Execution
```

즉 두 단계의 방어를 갖습니다.

```text
1차
허용된 Tool만 LLM에 노출

2차
실행 직전 Runtime Allowlist 검사
```

## 리뷰에서 찾은 allowed_tools=[] 버그

DAY10 구현을 검토하면서 의미 있는 버그도 하나 발견했습니다.

처음 구현은 다음과 비슷했습니다.

```python
selected_tools = set(
    allowed_tools or registry.keys()
)
```

문제는 Python에서 빈 리스트 `[]`가 False로 평가된다는 것입니다.

Report Agent는 의도적으로:

```python
allowed_tools = []
```

였지만 실제 계산은:

```text
[]
↓
False
↓
registry.keys()
↓
모든 Tool Schema 노출
```

이 되어버렸습니다.

Runtime Allowlist가 실제 실행은 차단했기 때문에 Tool이 실행되는 문제는 없었지만, **Tool이 없는 Agent에게 불필요한 Tool을 보여주지 않는다**는 설계 의도에는 맞지 않았습니다.

수정은 `None`과 빈 리스트의 의미를 구분하는 방식으로 했습니다.

```python
if allowed_tools is None:
    selected_tools = set(registry.keys())
else:
    selected_tools = set(allowed_tools)
```

이제 의미가 정확해졌습니다.

```text
None
= 별도 제한 없음 / 기존 전체 Tool

[]
= 명시적으로 Tool 없음
```

이 수정은 별도 커밋으로 반영했습니다.

```text
53b798c
fix: honor empty allowed_tools in tool schema filtering
```

이 경험을 통해 권한은 실행 시점에만 차단하는 것보다 **LLM에게 처음부터 불필요한 선택지를 주지 않는 것이 더 낫다**는 점을 확인했습니다.

## DAY11: Agent를 나눴다면 누가 순서를 정할까

Agent Definition을 네 개 만들었지만 이 상태만으로는 Multi-Agent가 협업하지 않습니다.

```text
Incident Analysis Agent
Knowledge Search Agent
Maintenance Recommendation Agent
Report Agent
```

사용자 요청에 따라 어떤 Agent를 실행할지, 여러 역할이 필요하다면 어떤 순서로 실행할지를 결정해야 합니다.

그래서 `AgentOrchestrator`를 추가했습니다.

초기에는 **Rule-based Routing(규칙 기반 라우팅)** 으로 시작했습니다.

예를 들어 요청에 다음 Intent가 있는지 Keyword로 판단합니다.

```text
장애 / 원인 / 분석
→ incident_analysis

매뉴얼 / SOP / 가이드
→ knowledge_search

정비 / 유지보수 / 교체
→ maintenance_recommendation

보고서 / 리포트 / 정리
→ report
```

LLM 기반 Router를 바로 넣지 않은 이유는 현재 단계에서는 Routing 구조 자체를 먼저 명확하게 검증하고 싶었기 때문입니다.

## Single Agent 선택과 Execution Plan은 다르다

기존 `select_agent()`는 하나의 Agent만 선택합니다.

```text
User
↓
select_agent
↓
maintenance_recommendation
```

하지만 복합 요청에서는 하나만 선택해서는 부족합니다.

```text
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘
```

필요한 작업은 두 개입니다.

```text
incident_analysis
↓
maintenance_recommendation
```

그래서 `build_execution_plan()`을 추가했습니다.

계획은 다음 형태로 구조화했습니다.

```text
AgentExecutionPlan
├─ agents
├─ primary_agent
├─ steps
└─ total_steps
```

각 Step에는 의존 Agent도 기록합니다.

```text
Step 1
incident_analysis

Step 2
maintenance_recommendation
Depends On: incident_analysis
```

Agent 실행 순서는 입력 문장의 등장 순서가 아니라 시스템에서 정의한 작업 흐름 순서를 따르게 했습니다.

```text
incident_analysis
→ knowledge_search
→ maintenance_recommendation
→ report
```

## Execution Plan을 실제로 실행하기

다음 단계는 계획만 만드는 것이 아니라 실제로 Agent를 순서대로 실행하는 것이었습니다.

`run_execution_plan()` 흐름은 다음과 같습니다.

```text
User Message
↓
build_execution_plan()
↓
Step 1 AgentDefinition 조회
↓
AgentService.run()
↓
결과 저장
↓
다음 Agent Input 생성
↓
Step 2 AgentService.run()
↓
...
↓
Final Output
```

중요한 점은 여기서도 Agent 실행 로직을 새로 만들지 않았다는 것입니다.

```python
AgentService.run(
    db=db,
    agent_definition=agent_definition,
    message=agent_input,
    max_steps=max_steps,
)
```

DAY10에서 만든 Shared Runner를 그대로 재사용했습니다.

## 이전 Agent 결과를 다음 Agent에게 전달

Agent를 순차 실행하는 것만으로는 충분하지 않습니다.

앞 Agent가 알아낸 내용을 뒤 Agent가 사용할 수 있어야 합니다.

그래서 Agent Input에 두 정보를 유지했습니다.

```text
Original User Request
+
Previous Agent Results
```

예를 들어:

```text
Original User Request:
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘

Previous Agent Results (reference context):

[incident_analysis]
베어링 마모 가능성이 높고 유사 장애에서 베어링 교체로 해결됨
```

이 Context를 Maintenance Recommendation Agent가 전달받습니다.

3개 이상의 Agent를 실행하는 경우에는 이전 결과들을 계속 누적합니다.

```text
[incident_analysis]
...

[knowledge_search]
...

→ maintenance_recommendation
```

이 구조를 통해 각 Agent가 독립적으로 처음부터 다시 분석하는 대신 앞 단계 결과를 참고할 수 있게 됐습니다.

## Multi-Agent 실행 결과도 구조화

실행 결과는 두 모델로 남겼습니다.

```text
AgentExecutionResult
├─ step
├─ agent
└─ output
```

```text
MultiAgentExecutionResult
├─ plan
├─ steps
└─ final_output
```

현재 `final_output`은 마지막으로 실행된 Agent의 결과입니다.

예를 들어:

```text
incident_analysis
↓
maintenance_recommendation
```

이라면 `maintenance_recommendation` 결과가 최종 결과가 됩니다.

마지막 단계가 Report Agent라면 Report 결과가 자연스럽게 최종 응답 역할을 합니다.

현재는 별도 Final Synthesis Agent를 추가하지 않았습니다. 실제 평가에서 정보 누락이나 결과 충돌이 발견되기 전까지는 불필요한 계층을 늘리지 않는 것이 낫다고 판단했습니다.

## 실제 Execution Plan 예시

입력:

```text
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘
```

계획:

```text
Step 1
incident_analysis

Step 2
maintenance_recommendation
```

실행:

```text
Original Request
↓
Incident Analysis Agent
↓
Incident Result
↓
Original Request + Incident Result
↓
Maintenance Recommendation Agent
↓
Final Output
```

더 복잡한 요청도 계획할 수 있습니다.

```text
장애 원인을 분석하고 관련 매뉴얼을 찾아서
예방 정비 방안을 보고서로 정리해줘
```

```text
incident_analysis
↓
knowledge_search
↓
maintenance_recommendation
↓
report
```

현재 Knowledge Search Agent에는 실제 Tool이 아직 없기 때문에 이 전체 흐름이 곧 실제 생산 기능이라는 뜻은 아닙니다. DAY10~11에서는 **역할 분리와 실행 구조를 먼저 만든 것**입니다.

## 테스트는 41개에서 83개까지 늘었다

DAY9 종료 시점에는 전체 테스트가 다음과 같았습니다.

```text
41 passed
```

DAY10에서 Agent Definition과 Tool Boundary 테스트가 추가됐고, DAY11에서는 Routing / Execution Plan / Sequential Execution / Context Propagation 테스트를 추가했습니다.

최종 결과는:

```text
83 passed
2 warnings
```

입니다.

주요 검증 항목은 다음과 같습니다.

- Agent별 name / role / allowed_tools
- Tool Schema Filtering
- Runtime Allowlist
- Single Agent Routing
- Multi-Agent Execution Plan
- 2 Agent Sequential Execution
- 3 Agent Context 누적
- 4 Agent Execution
- Original Message 보존
- Previous Result 전달
- Step Result 보존
- 마지막 Agent 결과의 final_output 반환
- 기존 DAY1~9 회귀 테스트

## 커밋 흐름

이번 단계의 구조 변화는 커밋에서도 순서대로 확인할 수 있습니다.

```text
e5e99fd
feat: add multi-agent foundation

53b798c
fix: honor empty allowed_tools in tool schema filtering

cfeec20
feat: add rule-based multi-agent orchestrator

460e574
feat: add multi-agent execution planning

0d5fa65
feat: add sequential multi-agent execution
```

## 구현하면서 이해한 점

### 1. Multi-Agent와 Orchestration은 같은 것이 아니다

```text
Multi-Agent
= 역할을 나눈다

Orchestration
= 나눈 역할을 연결한다
```

AgentDefinition 네 개를 만드는 것과 그 네 Agent를 실제로 협업시키는 것은 별개의 문제였습니다.

### 2. Agent를 늘려도 실행 엔진은 공유할 수 있다

Agent가 네 개라고 Agent Loop도 네 개 필요한 것은 아니었습니다.

```text
AgentDefinition
↓
Shared Runner
```

구조가 중복을 크게 줄였습니다.

### 3. 권한은 LLM 노출과 Runtime 실행을 모두 통제해야 한다

`allowed_tools=[]` 버그는 Runtime에서 차단된다고 끝이 아니었습니다.

LLM에게 불필요한 Tool을 보여주지 않는 것도 Agent 설계의 일부였습니다.

### 4. Multi-Agent의 핵심은 Context 전달이다

Agent를 여러 번 호출하는 것 자체보다 앞 Agent의 결과를 뒤 Agent가 실제로 활용할 수 있어야 의미가 있었습니다.

```text
Agent A Output
↓
Agent B Context
```

이 연결이 있어야 하나의 Workflow로 동작합니다.

## 현재 Factory Agent 구조

DAY11까지 진행하면서 구조는 다음 단계까지 왔습니다.

```text
User
↓
Orchestrator
↓
Execution Plan
↓
Agent
↓
Tool Calling
↓
Tool
↓
Agent Result
↓
Next Agent Context
↓
Final Output
```

처음에는 RAG 검색 시스템으로 시작했지만 이제는 여러 전문 Agent가 역할을 나누고 실행 흐름을 조정하는 구조까지 확장됐습니다.

다음 단계에서는 내부 Python Tool 연결을 넘어 **MCP(Model Context Protocol)** 를 학습하고, Tool을 표준 프로토콜로 제공하는 구조를 실험할 예정입니다.

## 한 문장으로 정리

> **DAY10~11의 핵심은 Agent를 여러 개 만든 것이 아니라, 기존 Agent Loop를 공유하면서 역할·Tool 권한을 분리하고, Execution Plan과 Context Propagation으로 여러 Agent가 하나의 작업 흐름을 수행하게 만든 것입니다.**
