---
title: "일반 RAG와 Agentic RAG는 뭐가 다를까? 외부 데이터까지 연결해서 이해하기"
description: "일반 RAG와 Agentic RAG의 차이를 검색 주체, Tool Calling, Agent Loop, 현재 데이터와 과거 데이터의 결합 관점에서 Factory Agent 예제로 정리합니다."
publishedAt: 2026-09-01
tags: ["Concept", "AI", "RAG", "Agentic RAG", "Agent", "Tool Calling", "Architecture"]
draft: false
---

RAG를 처음 구현했을 때는 구조가 비교적 단순했습니다.

```text
User Question
↓
Retriever
↓
Relevant Documents
↓
LLM
↓
Answer
```

사용자의 질문을 검색하고, 관련 문서를 LLM에게 제공한 뒤 답변을 생성합니다.

그런데 실제 업무형 Agent를 만들다 보면 한 가지 문제가 생깁니다.

> 검색해야 할 정보가 하나의 데이터 소스에만 있지 않다면 어떻게 해야 할까?

예를 들어 제조 장애 분석에서는 다음 두 종류의 정보가 동시에 필요할 수 있습니다.

```text
현재 설비 상태
= Telemetry / Alarm / Risk

과거 장애 이력
= Incident / Cause / Action / Result
```

이때 단순히 RAG 검색을 한 번 수행하는 것만으로는 충분하지 않습니다.

그래서 이번에는 **일반 RAG와 Agentic RAG의 차이**를 Factory Agent 구조를 기준으로 정리해봤습니다.

## 먼저 한 문장으로 구분하기

```text
RAG
= 검색한 정보를 LLM에게 제공

Agentic RAG
= Agent가 필요한 정보를 판단하고
  적절한 검색/Tool을 선택해서 여러 단계로 정보를 수집
```

가장 큰 차이는 **검색 자체가 고정된 단계인지, Agent가 선택하는 행동인지**입니다.

## 일반 RAG는 검색 경로가 정해져 있다

기본적인 RAG 흐름은 다음과 같습니다.

```text
Question
↓
Retrieval
↓
Context
↓
LLM
↓
Answer
```

Factory Agent 초반의 Incident 분석도 비슷했습니다.

```text
"모터 과열과 비슷한 장애를 찾아줘"
↓
search_incidents
↓
Vector / Keyword / RRF Retrieval
↓
관련 Incident
↓
LLM
```

이 구조의 장점은 단순하고 예측 가능하다는 것입니다.

하지만 질문이 다음처럼 바뀌면 상황이 달라집니다.

```text
Robot-01의 현재 상태를 확인하고
과거 비슷한 장애가 있었는지도 알려줘.
```

여기에는 서로 다른 두 종류의 정보가 필요합니다.

```text
현재 상태
→ Industrial Data

과거 장애
→ Incident RAG
```

## 단순 Workflow로도 구현할 수 있다

가장 쉬운 방법은 순서를 코드로 고정하는 것입니다.

```text
Step 1
현재 상태 조회

Step 2
Incident 검색

Step 3
답변 생성
```

코드로 표현하면 개념적으로 다음과 같습니다.

```python
status = get_equipment_status("Robot-01")
incidents = search_incidents("Robot-01")
answer = llm(status, incidents)
```

이 구조도 충분히 유용합니다.

하지만 사용자가 단순히:

```text
Robot-01 현재 상태만 알려줘.
```

라고 했는데도 항상 Incident 검색까지 수행하면 불필요한 작업이 발생합니다.

반대로:

```text
과거 Robot-01 장애 이력만 알려줘.
```

라는 질문에도 Telemetry를 무조건 조회할 필요는 없습니다.

이 차이가 Agentic RAG가 필요한 이유입니다.

## Agentic RAG에서는 Agent가 검색 여부를 판단한다

Agentic RAG에서는 다음 흐름을 사용합니다.

```text
User Request
↓
LLM / Agent 판단
↓
필요한 Tool 선택
↓
Tool Result
↓
LLM 재판단
↓
필요하면 다른 Tool 선택
↓
Final Answer
```

예를 들어 사용할 수 있는 Tool이 다음과 같다고 해보겠습니다.

```text
get_equipment_status
get_equipment_telemetry
get_high_risk_equipment
search_incidents
get_incident
get_equipment_incidents
```

사용자 질문:

```text
Robot-01의 현재 상태를 확인하고
과거 비슷한 장애도 찾아줘.
```

첫 번째 판단에서 Agent는 다음 Tool을 선택할 수 있습니다.

```text
get_equipment_status
```

결과:

```text
Robot-01
High Risk
Reason: tool_wear_threshold
```

이 결과를 다시 본 Agent는 아직 사용자가 요청한 "과거 비슷한 장애" 정보가 없다는 것을 알 수 있습니다.

그래서 다음 Tool을 선택할 수 있습니다.

```text
search_incidents
```

검색 결과 중 하나를 더 자세히 확인할 필요가 있다면:

```text
get_incident
```

까지 이어질 수 있습니다.

전체 흐름은 다음과 같습니다.

```text
User
↓
Agent
↓
get_equipment_status
↓
Current Status
↓
Agent 재판단
↓
search_incidents
↓
Historical Incidents
↓
Agent 재판단
↓
get_incident
↓
Detail
↓
Final Answer
```

## 그렇다면 Agent는 무엇을 보고 Tool을 선택할까

Agent가 Tool을 선택하는 데 중요한 정보는 크게 네 가지입니다.

```text
1. 사용자 질문
2. System Instruction
3. Tool 이름 / Description / Schema
4. 이전 Tool Result
```

예를 들어 Tool Description이 다음처럼 되어 있다고 해보겠습니다.

```text
get_equipment_status
= 현재 설비 상태, 최신 telemetry,
  현재 위험 여부와 위험 사유 조회

search_incidents
= 자연어 증상이나 장애 상황을 기반으로
  관련 Incident 후보 검색

get_incident
= 특정 Incident ID의 상세 정보 조회
```

LLM은 사용자 요청과 Tool Description을 비교해서 다음 행동을 선택합니다.

그래서 Agent 시스템에서는 Tool Description 자체가 상당히 중요합니다.

```text
"Get data"
```

처럼 애매한 Description보다:

```text
"현재 설비 상태와 최신 telemetry,
위험 여부를 확인할 때 사용"
```

처럼 역할이 명확한 설명이 Tool 선택 정확도에 훨씬 도움이 됩니다.

## Tool Calling과 Agentic RAG의 관계

Agentic RAG는 Tool Calling과 별개의 기술처럼 보이지만 실제로는 밀접하게 연결됩니다.

```text
Tool Calling
= 어떤 Tool을 호출할지 선택

Agent Loop
= Tool 결과를 보고 다시 판단

RAG Tool
= 검색 기능을 Tool 형태로 제공

Agentic RAG
= Agent Loop 안에서 RAG Tool과 다른 데이터 Tool을 함께 사용
```

Factory Agent에서는 `search_incidents`가 Historical RAG Tool 역할을 합니다.

```text
Agent
↓
search_incidents
↓
RRF Retrieval
↓
Historical Incident
```

여기에 현재 운영 데이터를 보는 Tool이 추가됐습니다.

```text
Agent
↓
get_equipment_status
↓
IndustrialDataService
↓
Current Telemetry
```

결국 Agent 입장에서는 둘 다 "사용할 수 있는 Tool"입니다.

## 현재 데이터와 과거 데이터는 역할이 다르다

Agentic RAG를 구현하면서 특히 중요했던 부분은 **현재 데이터와 과거 지식의 성격을 구분하는 것**이었습니다.

### Current Operational Data

```text
Equipment
Telemetry
Risk
```

현재 상태를 판단하기 위한 데이터입니다.

### Historical Incident Data

```text
Symptom
Cause
Action
Result
```

과거 유사 사례를 찾기 위한 데이터입니다.

둘을 합치면 다음과 같은 분석이 가능합니다.

```text
현재 Robot-01의 Tool Wear가 기준치를 초과했다.
+
과거 Robot-01에서 Tool 교체 지연으로
유사한 장애가 발생했다.
↓
현재 위험 원인과 조치 방향을 함께 제시
```

## Agentic RAG라고 해서 항상 많은 Tool을 써야 하는 것은 아니다

이 부분도 중요합니다.

Agentic RAG의 목적은 Tool을 많이 호출하는 것이 아닙니다.

```text
질문에 필요한 정보만 선택해서 조회하는 것
```

이 핵심입니다.

사용자가:

```text
현재 위험한 설비만 알려줘.
```

라고 한다면 `get_high_risk_equipment` 하나만 호출하고 끝날 수 있습니다.

사용자가:

```text
Incident ID 12번의 상세 원인을 알려줘.
```

라고 한다면 `get_incident` 하나만 필요할 수 있습니다.

즉 Agentic이라는 말은 "항상 여러 단계를 실행한다"는 뜻이 아니라 **다음 행동을 고정하지 않고 상황에 따라 선택한다**는 의미에 가깝습니다.

## Workflow와 Agent의 차이

둘을 비교하면 더 명확합니다.

| 구분 | Workflow | Agentic RAG |
|---|---|---|
| 실행 순서 | 코드에서 지정 | LLM/Agent가 선택 |
| Tool 사용 여부 | 고정 | 상황에 따라 선택 |
| 추가 조회 | 미리 설계 | Tool 결과를 보고 결정 가능 |
| 예측 가능성 | 높음 | 상대적으로 낮음 |
| 유연성 | 낮음 | 높음 |

어느 쪽이 항상 더 좋은 것은 아닙니다.

명확하고 고정된 업무는 Workflow가 더 적절할 수 있습니다.

반대로 질문에 따라 필요한 정보가 달라지고, 검색 결과에 따라 추가 행동이 달라지는 문제에는 Agent 방식이 유리합니다.

## Factory Agent에서의 최종 구조

현재 구조를 단순화하면 다음과 같습니다.

```text
User
↓
Incident Analysis Agent
↓
LLM Tool Decision
├─ Current Data
│  ├─ get_equipment_status
│  ├─ get_equipment_telemetry
│  └─ get_high_risk_equipment
│
└─ Historical Data
   ├─ search_incidents
   ├─ get_incident
   └─ get_equipment_incidents
↓
Tool Result
↓
Agent 재판단
↓
Final Answer
```

RAG가 없어지는 것이 아닙니다.

오히려 RAG가 **Agent가 필요할 때 선택해서 사용하는 검색 능력**으로 들어간 것입니다.

## 정리

일반 RAG와 Agentic RAG의 차이는 검색 기술 자체보다 **누가 다음 행동을 결정하느냐**에 있습니다.

```text
RAG
= 정해진 검색을 수행하고 Context 제공

Agentic RAG
= Agent가 질문과 현재 Context를 보고
  필요한 검색/Tool을 선택하고
  결과를 본 뒤 다음 행동을 다시 판단
```

한 문장으로 정리하면 다음과 같습니다.

> **Agentic RAG는 RAG를 대체하는 기술이 아니라, RAG를 Agent가 필요할 때 선택해서 사용할 수 있는 하나의 능력으로 확장하는 구조입니다.**
