---
title: "Multi-Agent와 Orchestration은 뭐가 다를까? Tool Calling까지 한 번에 정리"
description: "Tool Calling, Multi-Agent, Orchestration의 차이와 AgentDefinition, Tool Boundary, Routing, Execution Plan, Context Propagation의 관계를 정리한 기술 노트"
publishedAt: 2026-08-27
tags: ["Concept", "AI", "Agent", "Multi-Agent", "Orchestration", "Tool Calling"]
draft: false
---

AI Agent를 공부하다 보면 **Tool Calling**, **Multi-Agent**, **Orchestration**이 비슷하게 느껴질 때가 있습니다.

셋 다 결국 "다음에 무엇을 실행할지 결정한다"는 공통점이 있기 때문입니다.

하지만 실제 시스템에서는 서로 다른 레벨의 역할을 가집니다.

## 먼저 한 문장으로 구분하기

```text
Tool Calling
= Agent가 어떤 Tool을 사용할지 선택

Multi-Agent
= 책임과 Tool 권한을 여러 Agent로 분리

Orchestration
= 어떤 Agent를 어떤 순서로 실행할지 제어
```

구조적으로 보면 다음과 같습니다.

```text
Orchestrator
    ↓
Agent
    ↓
Tool Calling
    ↓
Tool
```

즉 Tool Calling은 Agent 내부의 행동 선택이고, Orchestration은 여러 Agent와 작업 흐름을 조정하는 상위 개념입니다.

## Tool Calling (도구 호출)

**Tool Calling(도구 호출)** 은 LLM이 현재 요청을 처리하기 위해 어떤 Tool을 사용할지 선택하는 메커니즘입니다.

예를 들어 제조 장애 분석 Agent가 다음 Tool을 가지고 있다고 해보겠습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

사용자가 "모터가 너무 뜨거워졌어"라고 요청하면 Agent는 먼저 `search_incidents`를 선택할 수 있습니다.

그리고 검색 결과를 본 뒤 `get_incident`를 다시 호출할 수 있습니다.

```text
User
↓
Agent
↓
search_incidents
↓
결과 관찰
↓
get_incident
↓
Final Answer
```

여기서 중요한 점은 Tool Calling의 선택 대상이 **Tool**이라는 것입니다.

## Multi-Agent (멀티 에이전트)

**Multi-Agent(멀티 에이전트)** 는 하나의 Agent에 모든 책임을 몰아넣지 않고 역할별로 Agent를 나누는 구조입니다.

예를 들어 Factory Agent에서는 다음과 같이 분리할 수 있습니다.

```text
Incident Analysis Agent
→ 장애 분석

Knowledge Search Agent
→ 매뉴얼 / SOP / 지식 검색

Maintenance Recommendation Agent
→ 유지보수 조치 추천

Report Agent
→ 결과를 보고서 형태로 정리
```

여기서 Agent가 다르다고 반드시 LLM 모델까지 달라야 하는 것은 아닙니다.

같은 LLM을 사용하더라도 다음이 다르면 서로 다른 Agent가 될 수 있습니다.

```text
Role
System Instruction
Allowed Tools
Responsibility
```

## AgentDefinition은 무엇인가?

Factory Agent에서는 Agent의 정적 설정을 `AgentDefinition`으로 분리했습니다.

개념적으로는 다음과 같습니다.

```python
class AgentDefinition:
    name: str
    description: str
    system_instruction: str
    allowed_tools: list[str]
```

이 구조의 핵심은 Agent별 실행 엔진을 따로 만드는 것이 아니라 **설정만 달리하고 실행 로직은 공유하는 것**입니다.

```text
AgentDefinition
      ↓
Shared Agent Runner
      ↓
Agent Loop
      ↓
AgentState
```

## Tool Boundary (도구 경계)

**Tool Boundary(도구 경계)** 는 각 Agent가 사용할 수 있는 Tool 범위를 제한하는 것입니다.

예를 들어 Incident Analysis Agent는 다음 Tool을 사용할 수 있습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

반면 Report Agent는 기존 분석 결과를 정리하는 역할이므로 Incident DB Tool을 직접 사용할 필요가 없습니다.

```text
Report Agent
allowed_tools = []
```

이렇게 역할과 Tool 권한을 함께 나누면 Agent의 책임 경계가 더 명확해집니다.

## 왜 Tool을 LLM에게도 제한해야 할까?

Tool 실행 직전에 Runtime에서 권한을 검사하는 것만으로도 실행 자체는 막을 수 있습니다.

하지만 더 좋은 구조는 애초에 허용되지 않은 Tool Schema를 LLM에게 보여주지 않는 것입니다.

```text
1차 방어
LLM에게 허용된 Tool Schema만 노출

2차 방어
Runtime에서 Allowed Tool 다시 검증
```

이런 방식을 **Defense in Depth(다층 방어)** 라고 볼 수 있습니다.

한 단계에서 실수가 생기더라도 다음 단계에서 다시 차단하는 구조입니다.

## Orchestration (오케스트레이션)

**Orchestration(오케스트레이션, 작업 흐름 조정)** 은 여러 Agent 중 무엇을 실행하고 어떤 순서로 연결할지 결정하는 역할입니다.

사용자가 다음과 같이 요청했다고 해보겠습니다.

```text
Robot-01 장애 원인을 분석하고 예방 정비 방법을 추천해줘
```

이 요청에는 두 가지 역할이 필요합니다.

```text
Incident Analysis
Maintenance Recommendation
```

Orchestrator는 이를 다음 실행 계획으로 만들 수 있습니다.

```text
Step 1
Incident Analysis Agent

Step 2
Maintenance Recommendation Agent
```

즉 Orchestration의 선택 대상은 Tool이 아니라 **Agent와 Workflow(작업 흐름)** 입니다.

## Routing과 Execution Plan

**Routing(라우팅)** 은 요청을 어떤 Agent에게 보낼지 결정하는 과정입니다.

단일 요청이라면 하나의 Agent만 선택할 수 있습니다.

```text
"PLC SOP 찾아줘"
→ Knowledge Search Agent
```

하지만 복합 요청에서는 하나의 Agent만 고르는 것으로 부족합니다.

이때 필요한 것이 **Execution Plan(실행 계획)** 입니다.

```text
사용자 요청
↓
Intent Detection
↓
Execution Plan
↓
Agent 1
↓
Agent 2
↓
Agent 3
```

## Context Propagation (컨텍스트 전달)

여러 Agent를 순차 실행하려면 앞 Agent의 결과가 다음 Agent에게 전달되어야 합니다.

이를 **Context Propagation(컨텍스트 전달)** 이라고 이해할 수 있습니다.

```text
Original User Request
+
Previous Agent Results
↓
Next Agent
```

예를 들어 첫 번째 Agent가 장애 원인을 분석했다면 두 번째 Maintenance Agent는 그 결과를 다시 참고해서 조치를 추천해야 합니다.

그렇지 않으면 각 Agent가 서로 독립적으로 동작해 Multi-Agent를 연결한 의미가 줄어듭니다.

## Tool Calling과 Orchestration 비교

| 구분 | Tool Calling | Orchestration |
|---|---|---|
| 선택 대상 | Tool | Agent / Workflow |
| 범위 | Agent 내부 | 시스템 전체 |
| 핵심 질문 | 어떤 기능을 실행할까? | 누가 어떤 순서로 처리할까? |
| 예 | `search_incidents` | `Incident → Maintenance → Report` |
| 목적 | 기능 실행 | 작업 흐름 조정 |

## Multi-Agent와 Orchestration은 같은가?

같지 않습니다.

Multi-Agent는 역할을 나누는 구조이고, Orchestration은 그 역할들을 연결하는 방식입니다.

```text
Multi-Agent
= 전문 팀을 만든다

Orchestration
= 그 팀의 작업 순서를 지휘한다
```

비유하면 다음과 같습니다.

```text
Orchestrator = 지휘자
Agent        = 연주자
Tool         = 악기
```

## 한 번에 정리하기

```text
Tool Calling
= Agent가 도구를 고른다

Multi-Agent
= 일을 전문 Agent별로 나눈다

Orchestration
= 여러 Agent를 어떤 순서로 실행할지 결정한다

Execution Plan
= 그 순서를 구조화한 계획

Context Propagation
= 앞 Agent의 결과를 다음 Agent에게 전달한다
```

이 개념들을 구분하면 Agent 시스템을 볼 때 어디까지가 Tool 실행이고, 어디부터가 Multi-Agent Workflow인지 훨씬 명확하게 이해할 수 있습니다.
