---
title: "Multi-Agent와 Orchestration은 뭐가 다를까? Tool Calling까지 한 번에 정리"
description: "Tool Calling, Multi-Agent, Orchestration의 차이를 구조와 역할 관점에서 정리하고 Agent Definition, Tool Boundary, Routing, Execution Plan, Context Propagation까지 연결해 설명합니다."
publishedAt: 2026-08-27
tags: ["Concept", "AI", "Agent", "Multi-Agent", "Orchestration", "Tool Calling", "Architecture"]
draft: false
---

AI Agent를 공부하다 보면 **Tool Calling(도구 호출)**, **Multi-Agent(멀티 에이전트)**, **Orchestration(오케스트레이션)** 이 서로 비슷하게 느껴질 때가 있습니다.

세 개 모두 결국 “다음에 무엇을 실행할 것인가?”를 다루기 때문입니다. 하지만 선택하는 대상과 책임의 범위가 다릅니다.

이번 글에서는 세 개념을 한 번에 연결해서 정리합니다.

## 먼저 한 문장으로 구분하기

```text
Tool Calling
= Agent가 어떤 Tool을 사용할지 선택

Multi-Agent
= 역할과 Tool 권한을 여러 Agent로 분리

Orchestration
= 어떤 Agent를 어떤 순서로 실행할지 제어
```

이 세 문장을 기억하면 전체 구조가 훨씬 쉽게 보입니다.

## Tool Calling은 무엇을 선택하는가

**Tool Calling(도구 호출)** 은 LLM이 사용자 요청을 이해하고 어떤 Tool과 Argument를 사용할지 결정하는 메커니즘입니다.

예를 들어 제조 장애 분석 시스템에 다음 Tool이 있다고 해보겠습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

사용자가 다음처럼 질문합니다.

```text
Robot-01 장애 이력을 알려줘.
```

LLM은 다음과 같이 판단할 수 있습니다.

```text
User
↓
LLM
↓
get_equipment_incidents 선택
↓
Application이 실제 Tool 실행
↓
Result
↓
Answer
```

중요한 점은 LLM이 Python 함수를 직접 실행하는 것이 아니라는 것입니다.

```text
LLM
= 어떤 Tool을 사용할지 결정

Application
= 실제 Tool을 실행
```

즉 Tool Calling의 핵심 질문은 다음과 같습니다.

> “이 요청을 처리하려면 어떤 기능을 호출해야 할까?”

## Agent Loop는 Tool Calling을 반복할 수 있게 한다

한 번의 Tool Calling만으로 끝나지 않는 요청도 있습니다.

```text
모터 과열과 비슷한 장애를 찾고,
가장 관련 있는 장애의 상세 원인과 조치를 알려줘.
```

이 경우에는 다음 두 단계가 필요합니다.

```text
search_incidents
↓
검색 결과의 incident_id 확인
↓
get_incident
↓
상세 정보 확인
```

이때 사용하는 구조가 **Agent Loop(에이전트 반복 루프)** 입니다.

```text
판단
↓
Tool 실행
↓
Result 관찰
↓
재판단
↓
다음 Tool 실행
```

Tool Calling이 “어떤 Tool을 쓸까?”라면 Agent Loop는 “Tool 결과를 보고 다음에는 무엇을 할까?”까지 확장합니다.

## 그런데 Tool이 계속 늘어나면 어떻게 될까

초기 Agent가 Tool 3개만 가진다면 크게 복잡하지 않습니다. 하지만 시스템이 발전하면 다음과 같이 늘어날 수 있습니다.

```text
search_incidents
get_incident
get_equipment_incidents
get_equipment_status
get_telemetry
get_alarms
search_manual
get_maintenance_history
create_report
...
```

하나의 Agent가 모든 역할과 Tool을 가지면 문제가 생깁니다.

- System Instruction이 길어집니다.
- Tool 선택지가 많아집니다.
- Agent의 책임 범위가 모호해집니다.
- 테스트가 어려워집니다.
- 권한 통제가 어려워집니다.

그래서 역할을 분리하기 시작합니다.

## Multi-Agent는 책임을 나누는 구조다

**Multi-Agent(멀티 에이전트)** 는 하나의 거대한 Agent에 모든 책임을 넣지 않고 목적별 Agent를 분리하는 구조입니다.

예를 들어 제조 장애 대응 시스템에서는 다음처럼 나눌 수 있습니다.

```text
Incident Analysis Agent
= 장애 원인 분석

Knowledge Search Agent
= Manual / SOP / Knowledge 검색

Maintenance Recommendation Agent
= 유지보수 조치 추천

Report Agent
= 분석 결과 보고서 정리
```

여기서 중요한 점은 Agent가 여러 개라고 해서 반드시 서로 다른 LLM을 사용해야 하는 것은 아니라는 것입니다.

같은 LLM을 사용하더라도 다음이 다르면 서로 다른 Agent로 동작할 수 있습니다.

```text
System Instruction
Allowed Tools
Responsibility
```

즉 개념적으로는 다음과 같습니다.

```text
같은 LLM
+
다른 역할
+
다른 Tool 권한
=
서로 다른 Agent
```

## Agent Definition이란

역할을 코드로 표현하려면 Agent의 정적 설정이 필요합니다. 이런 구조를 **Agent Definition(에이전트 정의)** 이라고 볼 수 있습니다.

```python
class AgentDefinition:
    name: str
    description: str
    system_instruction: str
    allowed_tools: list[str]
```

예를 들어 Incident Analysis Agent는 다음 Tool을 가질 수 있습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

반면 Report Agent는 이미 만들어진 결과를 정리하는 역할이라면 Tool이 없어도 됩니다.

```text
allowed_tools = []
```

이렇게 책임과 권한의 경계를 명확히 할 수 있습니다.

## Tool Boundary는 왜 중요한가

**Tool Boundary(도구 경계)** 는 각 Agent가 사용할 수 있는 Tool의 범위를 말합니다.

예를 들어 Report Agent가 Incident DB를 직접 검색하기 시작하면 역할 분리의 의미가 약해집니다.

```text
Report Agent
→ search_incidents 호출
```

보다 다음 구조가 명확합니다.

```text
Incident Analysis Agent
→ 분석 결과 생성

Report Agent
→ 전달받은 결과를 보고서로 변환
```

Agent별 Tool 제한은 **Least Privilege(최소 권한 원칙)** 과도 연결됩니다. 필요한 Agent에게 필요한 기능만 허용합니다.

## Tool 권한은 두 번 확인하는 것이 좋다

Agent에게 허용된 Tool만 LLM에 보여주는 것이 첫 번째 방어선입니다.

```text
AgentDefinition.allowed_tools
↓
Tool Schema Filtering
↓
LLM은 허용된 Tool만 확인
```

하지만 이것만으로 끝내지 않습니다. 실제 실행 직전에도 다시 확인할 수 있습니다.

```text
LLM Tool Request
↓
Runtime Allowlist Validation
↓
허용된 경우에만 실행
```

이런 구조를 **Defense in Depth(다층 방어)** 라고 부를 수 있습니다.

```text
1차 방어
LLM에게 허용 Tool만 노출

2차 방어
Runtime에서 다시 권한 검사
```

## Multi-Agent만 만들면 알아서 협업할까

아닙니다.

Agent를 여러 개 정의했다고 해서 시스템이 자동으로 어떤 Agent를 실행할지 판단해주지는 않습니다.

```text
Incident Analysis Agent
Knowledge Search Agent
Maintenance Recommendation Agent
Report Agent
```

이 상태는 역할이 나뉘어 있을 뿐입니다.

사용자 요청을 보고 어떤 Agent가 필요한지, 어떤 순서로 실행할지 결정하는 계층이 필요합니다. 그것이 Orchestration입니다.

## Orchestration은 무엇인가

**Orchestration(오케스트레이션, 작업 흐름 조정)** 은 여러 Agent와 작업을 어떤 순서로 실행할지 제어하는 구조입니다.

사용자가 다음처럼 요청한다고 해보겠습니다.

```text
Robot-01 장애 원인을 분석하고 예방 정비 방법을 추천해줘.
```

필요한 Agent는 두 개입니다.

```text
Incident Analysis Agent
↓
Maintenance Recommendation Agent
```

사용자가 다음처럼 요청한다면 더 길어질 수 있습니다.

```text
장애 원인을 분석하고 관련 매뉴얼을 찾아서
예방 정비 방안을 보고서로 정리해줘.
```

```text
Incident Analysis Agent
↓
Knowledge Search Agent
↓
Maintenance Recommendation Agent
↓
Report Agent
```

이 순서를 결정하고 실행하는 것이 Orchestrator의 역할입니다.

## Routing과 Execution Plan

Orchestration에는 보통 두 단계가 있습니다.

첫 번째는 **Routing(라우팅)** 입니다.

```text
사용자 요청
↓
어떤 Agent가 필요한가?
```

두 번째는 **Execution Plan(실행 계획)** 입니다.

```text
어떤 Agent들을
어떤 순서로
실행할 것인가?
```

예를 들어:

```text
User Request
"장애 원인을 분석하고 정비 방법 추천해줘"

↓ Routing / Intent Detection

incident_analysis
maintenance_recommendation

↓ Execution Plan

Step 1 incident_analysis
Step 2 maintenance_recommendation
```

## Agent 사이에는 Context가 필요하다

Agent를 순서대로 실행해도 이전 결과가 다음 Agent에게 전달되지 않으면 협업이라고 보기 어렵습니다.

예를 들어:

```text
Incident Analysis Agent
→ 베어링 마모 가능성이 높음
```

이 결과를 Maintenance Recommendation Agent가 알아야 합니다.

그래서 다음 입력은 원본 요청뿐 아니라 이전 결과를 포함할 수 있습니다.

```text
Original User Request:
Robot-01 장애 원인을 분석하고 예방 정비 방법 추천해줘

Previous Agent Results:
[incident_analysis]
베어링 마모 가능성이 높음
```

이 방식을 **Context Propagation(컨텍스트 전달)** 이라고 볼 수 있습니다.

## Tool Calling과 Orchestration이 비슷해 보이는 이유

둘 다 선택을 하기 때문에 비슷하게 느껴집니다. 하지만 선택 대상이 다릅니다.

| 구분 | Tool Calling | Orchestration |
|---|---|---|
| 선택 대상 | Tool | Agent / Task / Workflow |
| 범위 | Agent 내부 | 시스템 전체 |
| 핵심 질문 | 어떤 기능을 호출할까? | 누가 어떤 순서로 일할까? |
| 예 | `search_incidents` | `incident_analysis → report` |

구조적으로는 다음과 같이 볼 수 있습니다.

```text
Orchestrator
    ↓
Agent
    ↓
Tool Calling
    ↓
Tool
```

## 가장 쉬운 비유

오케스트라를 생각하면 이해하기 쉽습니다.

```text
Orchestrator
= 지휘자

Agent
= 연주자

Tool
= 악기
```

연주자는 상황에 맞는 악기를 사용할 수 있습니다. 하지만 여러 연주자가 언제 연주하고 누구의 결과를 이어받을지 조정하는 것은 지휘자의 역할입니다.

## 정리

세 개념은 서로 대체 관계가 아니라 계층적으로 연결됩니다.

```text
Tool Calling
= 기능 선택

Agent Loop
= 실행 결과를 보고 다음 기능을 다시 선택

Multi-Agent
= 책임과 권한을 전문 Agent별로 분리

Orchestration
= 여러 Agent의 실행 순서와 Context 흐름을 제어
```

한 문장으로 정리하면 다음과 같습니다.

> **Tool Calling은 Agent가 도구를 고르는 기술이고, Multi-Agent는 역할을 나누는 구조이며, Orchestration은 여러 Agent가 함께 일하도록 전체 흐름을 지휘하는 구조입니다.**
