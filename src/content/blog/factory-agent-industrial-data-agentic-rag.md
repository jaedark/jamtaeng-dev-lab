---
title: "Factory Agent에 산업 데이터를 연결하고 Agentic RAG로 확장한 과정"
description: "AI4I 기반 외부 산업 데이터를 Adapter와 Service 계층으로 연결하고, Industrial Tool과 Incident RAG를 하나의 Agent Loop에서 조합하도록 확장한 DAY14~15 개발 기록입니다."
publishedAt: 2026-09-01
tags: ["AI", "RAG", "Agentic RAG", "Agent", "Architecture", "Factory Agent", "Industrial Data"]
draft: false
---

DAY13까지 Factory Agent는 MCP Server와 Client를 구현해 기존 Tool을 표준 인터페이스로 노출하고 동적으로 발견할 수 있는 구조까지 만들었습니다.

하지만 실제 제조 현장형 Agent를 생각하면 중요한 문제가 하나 남아 있었습니다.

> 과거 장애이력만 검색해서는 현재 설비 상태를 알 수 없다.

기존 Incident RAG는 과거 사례를 찾는 데는 적합했습니다.

```text
User
↓
search_incidents
↓
RRF Retrieval
↓
Historical Incident
↓
LLM
```

하지만 실제 장애 분석에서는 현재 설비의 온도, 회전속도, Tool Wear, Alarm 같은 운영 데이터도 필요합니다.

그래서 DAY14~15에서는 다음 두 단계를 진행했습니다.

```text
DAY14
External Industrial Data Integration

DAY15
Agentic RAG
```

핵심 목표는 외부 산업 데이터를 기존 Factory Agent 구조에 억지로 섞지 않고, **Adapter 경계를 만든 뒤 Agent가 필요할 때 현재 데이터와 과거 장애 데이터를 함께 선택해서 사용하도록 만드는 것**이었습니다.

## DAY14 시작 전 구조

기존 Factory Agent의 데이터 흐름은 Incident 중심이었습니다.

```text
Agent / Tool
↓
IncidentService
↓
IncidentRepository
↓
SQLite
```

이 구조에 외부 CSV를 직접 연결하는 것은 피하고 싶었습니다.

예를 들어 Service나 Tool에서 다음처럼 외부 컬럼명을 직접 사용하면:

```text
Product ID
Air temperature [K]
Process temperature [K]
Rotational speed [rpm]
```

향후 데이터 소스를 MES API나 설비 DB로 바꿀 때 상위 계층까지 모두 수정해야 합니다.

그래서 외부 데이터 전용 Integration Boundary를 추가했습니다.

## DAY14: External Source와 내부 Domain Model 사이에 Adapter 추가

구조는 다음과 같습니다.

```text
External Source
↓
IndustrialDataAdapter
↓
Domain Model
↓
IndustrialDataService
```

사용한 데이터는 AI4I 2020 Predictive Maintenance 형태의 소규모 CSV 샘플입니다.

전체 데이터셋을 Repository에 넣지 않고, 구조를 검증할 수 있는 대표 샘플만 사용했습니다.

주요 컬럼은 다음과 같습니다.

```text
UDI
Product ID
Type
Air temperature [K]
Process temperature [K]
Rotational speed [rpm]
Torque [Nm]
Tool wear [min]
Machine failure
TWF / HDF / PWF / OSF / RNF
```

## 외부 컬럼을 내부 필드로 변환

Adapter는 외부 포맷을 내부 모델로 변환합니다.

예를 들어:

```text
Product ID
→ equipment_id

Type
→ equipment_type

Air temperature [K]
→ air_temperature_k

Process temperature [K]
→ process_temperature_k

Rotational speed [rpm]
→ rotational_speed_rpm
```

중요한 점은 이 Mapping 규칙이 Adapter 밖으로 나오지 않는다는 것입니다.

```text
IndustrialDataService
= Product ID라는 컬럼명을 모름

Agent
= CSV가 존재한다는 사실도 모름
```

외부 데이터의 차이는 Adapter가 흡수합니다.

## 내부 제조 Domain Model 정의

외부 데이터를 그대로 쓰지 않고 다음 모델로 정리했습니다.

```text
Equipment
Telemetry
Alarm
Maintenance
HighRiskEquipment
```

역할은 다음과 같습니다.

### Equipment

설비의 기본 정보입니다.

```text
equipment_id
equipment_name
equipment_type
```

### Telemetry

현재 또는 시점별 설비 측정값입니다.

```text
air_temperature_k
process_temperature_k
rotational_speed_rpm
torque_nm
tool_wear_min
machine_failure
```

### Alarm

AI4I failure flag를 기반으로 만든 경보 형태의 파생 View입니다.

```text
TWF
HDF
PWF
OSF
RNF
```

를 내부 Alarm Code로 변환했습니다.

### Maintenance

Tool Wear나 Failure 조건에 따라 점검 항목을 파생했습니다.

현재는 실제 Maintenance DB가 아니라 학습용 synthetic view입니다.

실제 환경이라면:

```text
Maintenance DB
↓
MaintenanceAdapter
↓
Maintenance Domain Model
```

같은 구조가 더 자연스럽습니다.

## IndustrialDataSource Protocol로 Service를 데이터 원본에서 분리

DAY14에서 가장 중요하게 본 설계는 Service가 CSV 구현체를 직접 의존하지 않는 것입니다.

개념적으로는 다음과 같습니다.

```python
class IndustrialDataSource(Protocol):
    def load_equipment(self): ...
    def load_telemetry(self, equipment_id=None): ...
    def load_alarms(self, equipment_id=None): ...
    def load_maintenance(self, equipment_id=None): ...
```

`IndustrialDataService`는 이 Protocol만 사용합니다.

```text
IndustrialDataService
↓
IndustrialDataSource
↓
IndustrialDataAdapter
↓
CSV
```

따라서 나중에 다음과 같이 바꿀 수 있습니다.

```text
IndustrialDataService
↓
IndustrialDataSource
↓
MESAdapter
↓
MES API
```

또는:

```text
IndustrialDataService
↓
IndustrialDataSource
↓
EquipmentDBAdapter
↓
설비 DB
```

상위 Agent 구조를 바꿀 필요가 없도록 경계를 잡았습니다.

## High Risk 판정은 ML이 아니라 deterministic rule로 시작

이번 단계의 목표는 Predictive Maintenance 모델을 만드는 것이 아니었습니다.

그래서 High Risk 판정은 단순 규칙으로 만들었습니다.

```text
machine_failure == True
또는
tool_wear_min >= 200
또는
process_temperature_k - air_temperature_k >= 12.0
```

초기에는 온도 차이 임계값이 너무 낮아 `Pump-07`이 고위험 설비로 오탐되는 문제가 있었습니다.

샘플 데이터 기준을 다시 확인하고 임계값을 `12.0`으로 조정했습니다.

이 과정에서 중요한 점은 이 규칙이 ML 모델이 아니라 **외부 데이터를 Service에서 의미 있는 상태 정보로 가공하는 예제**라는 것입니다.

## DAY14 결과

최종 데이터 구조는 다음과 같아졌습니다.

```text
AI4I CSV
↓
IndustrialDataAdapter
↓
Equipment / Telemetry / Alarm / Maintenance
↓
IndustrialDataService
```

기존 Incident DB와 Agent, MCP는 변경하지 않았습니다.

테스트 결과는:

```text
112 passed
1 warning
```

이었습니다.

## DAY15: Industrial Data를 Agent가 사용할 Tool로 노출

DAY14에서는 데이터 계층까지만 만들었습니다.

아직 Agent는 `IndustrialDataService`의 존재를 몰랐습니다.

그래서 DAY15에서는 Service를 Tool로 감쌌습니다.

추가한 Tool은 세 개입니다.

```text
get_equipment_status
get_equipment_telemetry
get_high_risk_equipment
```

구조는 다음과 같습니다.

```text
Agent
↓
ToolCallingService
↓
Industrial Tool
↓
IndustrialDataService
↓
IndustrialDataSource
↓
Adapter
↓
CSV
```

Tool이 CSV를 직접 읽지 않도록 DAY14 경계를 그대로 유지했습니다.

## get_equipment_status를 상태 요약 Tool로 만들기

Agent가 현재 설비 상태를 확인할 때 여러 Service 호출을 직접 조합하게 만들고 싶지는 않았습니다.

그래서 `get_equipment_status`가 다음 정보를 하나로 묶어 반환합니다.

```text
equipment
latest_telemetry
is_high_risk
risk_reasons
```

개념적으로:

```json
{
  "equipment": {
    "equipment_id": "Robot-01"
  },
  "latest_telemetry": {
    "tool_wear_min": 210
  },
  "is_high_risk": true,
  "risk_reasons": [
    "tool_wear_threshold"
  ]
}
```

형태입니다.

Agent 입장에서는 "현재 상태"를 확인할 때 이 Tool 하나로 핵심 정보를 얻을 수 있습니다.

## 기존 Tool Registry에 Industrial Tool 추가

기존 Tool은 세 개였습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

DAY15 이후에는 여섯 개가 됐습니다.

```text
search_incidents
get_incident
get_equipment_incidents
get_equipment_status
get_equipment_telemetry
get_high_risk_equipment
```

하지만 모든 Agent에게 Tool 여섯 개를 전부 허용하지 않았습니다.

## Agent별 Allowed Tools 유지

Incident Analysis Agent는 현재 상태와 과거 장애를 함께 분석해야 하기 때문에 여섯 Tool을 모두 사용할 수 있습니다.

```text
Incident Analysis Agent
├─ search_incidents
├─ get_incident
├─ get_equipment_incidents
├─ get_equipment_status
├─ get_equipment_telemetry
└─ get_high_risk_equipment
```

Maintenance Recommendation Agent는 유지보수 판단에 필요한 범위만 허용했습니다.

```text
Maintenance Recommendation Agent
├─ search_incidents
├─ get_incident
├─ get_equipment_status
├─ get_equipment_telemetry
└─ get_high_risk_equipment
```

반면 Report Agent와 Knowledge Search Agent는 현재 Tool을 추가하지 않았습니다.

```text
allowed_tools = []
```

DAY10에서 만든 Least Privilege 구조를 그대로 유지했습니다.

## Tool Description이 Agent 판단에 중요하다

Industrial Tool을 Registry에 추가하는 것만으로는 충분하지 않습니다.

LLM이 각 Tool의 역할을 구분할 수 있어야 합니다.

예를 들어:

```text
get_equipment_status
= 현재 설비 상태, 최신 telemetry,
  위험 여부와 위험 사유 확인
```

```text
search_incidents
= 증상이나 장애 상황을 기반으로
  과거 유사 Incident 검색
```

```text
get_incident
= 검색 결과 중 하나를 선택해
  상세 원인과 조치 확인
```

이 Description을 보고 Agent가 다음 행동을 선택합니다.

즉 Agent 판단을 개선하려면 모델만 바꾸는 것이 아니라 **Tool 이름과 Description, Schema를 명확하게 설계하는 것**도 중요합니다.

## Agentic RAG 시나리오

DAY15에서 검증한 핵심 시나리오는 다음 요청입니다.

```text
Robot-01의 현재 상태를 확인하고
과거 비슷한 장애이력을 찾아줘.
```

호출 순서를 코드에서 강제로 정하지 않았습니다.

Mock LLM 응답을 이용해 Agent Loop가 다음 실행을 처리할 수 있는지 검증했습니다.

### 2-Step Scenario

```text
User
↓
get_equipment_status
↓
Agent 재판단
↓
search_incidents
↓
Agent 재판단
↓
Final Answer
```

### 3-Step Scenario

```text
User
↓
get_equipment_status
↓
search_incidents
↓
get_incident
↓
Final Answer
```

각 Tool 실행은 기존 DAY9의 `AgentStep`에 그대로 기록됩니다.

```text
Step 1
get_equipment_status

Step 2
search_incidents

Step 3
get_incident
```

기존 Agent Loop를 복제하거나 별도 Agentic RAG 엔진을 만들지 않았습니다.

## 일반 RAG에서 Agentic RAG로 바뀐 지점

기존 구조는:

```text
Question
↓
Incident Retrieval
↓
Context
↓
Answer
```

이었습니다.

DAY15 이후에는:

```text
Question
↓
Agent
↓
필요한 Data Source 판단
├─ Current Industrial Data
└─ Historical Incident RAG
↓
Tool Result 관찰
↓
필요하면 추가 조회
↓
Answer
```

로 확장됐습니다.

중요한 점은 RAG를 버린 것이 아니라는 것입니다.

```text
search_incidents
= 여전히 기존 RRF Retrieval 사용
```

RAG가 Agent가 사용할 수 있는 여러 능력 중 하나가 됐습니다.

## Current Data와 Historical Data를 분리한 이유

현재 운영 데이터와 과거 장애이력은 성격이 다릅니다.

```text
Current Operational Context
= 현재 설비가 어떤 상태인가?

Historical Incident Context
= 과거 비슷한 상황에서 무엇이 원인이었고 어떻게 해결했는가?
```

둘을 분리한 뒤 Agent가 필요할 때 결합하면 다음과 같은 분석이 가능합니다.

```text
현재 Robot-01 Tool Wear 기준 초과
+
과거 유사 장애에서 Tool 교체 지연 확인
↓
현재 위험 원인 + 과거 근거 기반 조치 제안
```

이 구조가 Factory Agent를 단순 RAG 챗봇보다 업무형 Agent에 가깝게 만들어주는 부분이라고 생각합니다.

## 기존 MCP는 건드리지 않았다

DAY12~13에서 구현한 MCP Server / Client는 이번 단계에서 수정하지 않았습니다.

이유는 DAY15의 학습 목표가 MCP 확장이 아니라 **Agent 내부에서 여러 데이터 소스를 선택하는 구조**를 검증하는 것이었기 때문입니다.

```text
DAY12~13
MCP Boundary

DAY14
External Data Boundary

DAY15
Agentic RAG
```

각 학습 포인트를 분리했습니다.

## 테스트 결과

DAY14 종료:

```text
112 passed
1 warning
```

DAY15 종료:

```text
120 passed
1 warning
```

추가 검증에는 다음이 포함됐습니다.

```text
Industrial Tool 직접 호출
Tool Schema 생성
Agent별 Allowed Tool
Report Agent Tool 차단
2-Step Agentic RAG
3-Step Execution Trace
Equipment Not Found
기존 Incident / MCP / Orchestrator 회귀
```

DAY15 commit은 다음입니다.

```text
c3c949a
feat: add agentic rag with industrial tools
```

## 이번 단계에서 배운 점

이번 DAY14~15에서 가장 크게 느낀 것은 Agent에 데이터를 붙이는 것보다 **데이터 접근 경계를 어떻게 설계할지**가 먼저라는 점입니다.

외부 데이터를 바로 Tool이나 Agent에 넣었다면 구조는 빠르게 만들 수 있었을 것입니다.

하지만:

```text
Agent → CSV
```

가 되어버리면 다음 데이터 소스로 확장하기 어렵습니다.

대신:

```text
Agent
↓
Tool
↓
Service
↓
Data Source Interface
↓
Adapter
↓
External System
```

로 나누니 외부 시스템과 Agent의 책임이 분리됐습니다.

그리고 Agentic RAG의 핵심도 Tool을 많이 사용하는 것이 아니었습니다.

```text
현재 질문에 필요한 정보가 무엇인지 판단하고
필요한 데이터만 선택해서 가져오는 것
```

이 본질에 더 가깝습니다.

## 다음 단계

다음 DAY16은 **Memory & Context**입니다.

현재 Agent는 하나의 실행 안에서는 Tool 결과를 계속 누적해서 다음 판단에 사용할 수 있습니다.

하지만 새로운 요청이 시작되면 다음 문제가 생깁니다.

```text
이전 대화에서 Robot-01을 분석했다는 사실을 기억해야 할까?

Tool Result를 다시 조회해야 할까?

Conversation Context와 장기 Memory는 어떻게 구분해야 할까?
```

다음 단계에서는 지금까지 만든 Agentic RAG 위에 Context와 Memory 경계를 추가할 예정입니다.

## 정리

DAY14~15의 변화를 한 번에 정리하면 다음과 같습니다.

```text
AI4I CSV
↓
IndustrialDataAdapter
↓
IndustrialDataService
↓
Industrial Tool
↓
Agent
├─ Current Operational Data
└─ Historical Incident RAG
↓
Multi-Step Reasoning
↓
Final Answer
```

한 문장으로 정리하면:

> **외부 산업 데이터를 Adapter로 격리한 뒤 Tool로 노출하고, 기존 Incident RAG와 함께 Agent가 필요에 따라 선택하도록 확장하면서 Factory Agent를 일반 RAG에서 Agentic RAG 구조로 발전시켰습니다.**
