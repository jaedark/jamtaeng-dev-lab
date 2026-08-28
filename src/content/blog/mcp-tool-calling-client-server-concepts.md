---
title: "MCP란 무엇인가? Tool Calling·Client·Server 구조를 Factory Agent로 이해하기"
description: "Model Context Protocol의 Host, Client, Server, Tool, Resource, Prompt 구조와 Tool Calling과 MCP의 차이를 Factory Agent 구현 흐름으로 정리합니다."
publishedAt: 2026-08-28
tags: ["Concept", "AI", "Agent", "MCP", "Tool Calling", "Architecture"]
draft: false
---

Tool Calling을 구현하고 Agent Loop, Multi-Agent, Orchestration까지 확장하다 보니 다음 질문이 생겼습니다.

> 이미 Agent가 Tool을 호출할 수 있는데 MCP는 왜 필요한가?

처음에는 MCP도 결국 메서드를 호출하는 기술처럼 보였습니다. 실제로 Tool이라는 이름 때문에 기존 Function Calling과도 비슷하게 느껴졌습니다.

하지만 직접 MCP Server와 Client를 각각 구현해보니 역할이 명확히 달랐습니다.

```text
Tool Calling
= AI가 어떤 Tool을 사용할지 결정

MCP
= Tool과 데이터를 어떤 표준 방식으로 제공하고 연결할지 정의
```

이번 글에서는 Factory Agent에서 기존 Python Tool을 MCP Server로 노출하고, 다시 MCP Client가 동적으로 발견하는 구조를 기준으로 MCP의 핵심 개념을 정리합니다.

## 기존 Tool Calling 구조

Factory Agent에는 이미 다음 Tool이 있었습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

Agent가 Gemini Tool Calling을 통해 Tool을 선택하면 애플리케이션이 내부 Python 함수를 실행합니다.

```text
User
↓
Agent / LLM
↓
Tool Calling
↓
ToolCallingService
↓
Python Function
↓
Service / Repository / DB
```

이 구조의 핵심은 **Agent가 어떤 Tool을 사용할지 판단한다는 것**입니다.

예를 들어 사용자가 다음과 같이 요청합니다.

```text
Robot-01과 비슷한 장애를 찾아줘
```

LLM이 `search_incidents`가 필요하다고 판단하고 Tool Call을 생성합니다.

즉 Tool Calling의 관심사는 다음 질문입니다.

> 지금 어떤 기능을 실행해야 하는가?

## 그러면 MCP는 무엇인가

MCP는 Model Context Protocol의 약자입니다.

AI 애플리케이션이 Tool, Resource, Prompt 같은 외부 기능과 Context를 **공통 프로토콜로 연결하기 위한 규격**입니다.

Factory Agent 관점에서 보면 기존에는 Tool 목록과 실행 방법이 애플리케이션 내부 구현에 묶여 있었습니다.

```text
Factory Agent
↓
ToolCallingService
↓
Python Tool Registry
```

MCP를 사용하면 Tool을 별도의 MCP Server가 제공할 수 있습니다.

```text
Factory Agent
↓
MCP Client
↓
MCP Server
↓
Tool
```

Tool의 Business Logic을 바꾼 것이 아니라 **Tool을 사용하는 입구를 표준화한 것**입니다.

## MCP의 핵심 구성 요소

MCP를 이해할 때 먼저 Host, Client, Server를 구분해야 합니다.

```text
Host
└─ MCP Client
     ↓
   MCP Server
     ├─ Tools
     ├─ Resources
     └─ Prompts
```

### Host

AI 애플리케이션 전체입니다.

예를 들면 Claude Desktop, IDE Agent, 자체 AI Application 등이 Host가 될 수 있습니다.

Factory Agent가 MCP를 실제 Agent 실행 경로에 연결한다면 Factory Agent 역시 Host 역할을 하게 됩니다.

### MCP Client

Host 안에서 MCP Server와 통신하는 계층입니다.

Client가 담당하는 대표 동작은 다음과 같습니다.

```text
tools/list
tools/call
resources/list
resources/read
prompts/list
prompts/get
```

DAY13에서는 이 중 `tools/list`와 `tools/call`을 직접 사용했습니다.

### MCP Server

Tool, Resource, Prompt를 외부에 제공하는 쪽입니다.

Factory Agent에서는 기존 장애 조회 기능을 그대로 재사용해서 다음 세 Tool을 MCP Server에 노출했습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

## Tool, Resource, Prompt의 차이

MCP에서는 모든 것을 Tool로 취급하지 않습니다.

### Tool

실행 가능한 기능입니다.

```text
search_incidents(query="motor overheat")
```

메서드나 Command에 가장 가까운 개념입니다.

### Resource

읽어서 Context로 활용할 수 있는 데이터입니다.

예를 들어 향후 Factory Agent에서 다음과 같은 구조를 생각할 수 있습니다.

```text
equipment://Robot-01
manual://Robot-01
sop://motor-overheat
```

### Prompt

재사용 가능한 Prompt Template입니다.

```text
incident-analysis
maintenance-report
```

DAY12~13에서는 MCP의 핵심 흐름을 먼저 확인하기 위해 Resource와 Prompt는 추가하지 않고 Tool만 구현했습니다.

## Tool Calling과 MCP는 경쟁 관계가 아니다

이 부분이 가장 중요했습니다.

처음에는 MCP를 도입하면 기존 Tool Calling이 없어지는 것처럼 느껴질 수 있습니다.

실제로는 계층이 다릅니다.

```text
LLM
↓
Tool Calling
↓
MCP Client
↓
MCP Server
↓
Tool
```

Tool Calling은 Agent가 **무엇을 실행할지 결정**합니다.

MCP는 결정된 Tool을 **어떻게 발견하고 연결하고 호출할지 표준화**합니다.

따라서 다음처럼 기억하면 이해하기 쉽습니다.

```text
Tool Calling
= 선택

MCP
= 연결
```

## DAY12: 기존 Python Tool을 MCP Server로 노출

MCP를 공부하면서 가장 중요하게 본 것은 기존 Business Logic을 다시 만들지 않는 것이었습니다.

기존 구조는 이미 다음처럼 되어 있었습니다.

```text
incident_tools
↓
IncidentService / RrfSearchService
↓
Repository
↓
DB
```

그래서 MCP Server는 Adapter 역할만 담당하도록 만들었습니다.

```python
@mcp_server.tool()
def search_incidents(
    query: str,
    top_k: int = 3,
) -> list[dict]:
    return _run_with_db(
        search_incidents_tool,
        query=query,
        top_k=top_k,
    )
```

MCP 안에서 검색 알고리즘이나 Repository 코드를 다시 구현하지 않았습니다.

```text
MCP Tool
↓
기존 incident_tools
↓
기존 Service
↓
기존 Repository
```

같은 핵심 로직에 새로운 표준 인터페이스를 하나 추가한 것입니다.

## DAY13: MCP Client가 Tool을 발견한다

MCP Server를 만든 것만으로는 MCP의 장점이 크게 체감되지 않았습니다.

DAY13에서 Client를 구현하면서 차이가 명확해졌습니다.

기존 방식에서는 Tool 목록을 애플리케이션이 알고 있습니다.

```python
TOOL_REGISTRY = {
    "search_incidents": ...,
    "get_incident": ...,
}
```

MCP Client에서는 Server에 직접 요청합니다.

```python
result = await client.list_tools()
```

그리고 응답을 애플리케이션의 Tool Definition으로 변환합니다.

```python
MCPToolDefinition(
    name=tool.name,
    description=tool.description,
    input_schema=tool.input_schema,
)
```

구조적으로 보면 다음과 같습니다.

```text
MCP Client
↓
tools/list
↓
MCP Server
↓
Tool Metadata

name
description
inputSchema
```

이것이 **Tool Discovery**입니다.

## Tool Discovery가 중요한 이유

Tool이 코드에 하드코딩되어 있으면 Tool 구성이 바뀔 때 Consumer 코드도 수정해야 할 수 있습니다.

```text
Client
search_incidents 알고 있음
get_incident 알고 있음
```

MCP에서는 Server가 Tool Definition의 Source of Truth가 됩니다.

```text
Server Tool 추가
↓
Client tools/list
↓
새 Tool 발견
```

물론 발견됐다고 LLM이 자동으로 올바르게 사용하는 것은 아닙니다. Agent에게 어떤 Tool을 노출할지, 권한을 어떻게 제한할지는 여전히 별도의 설계가 필요합니다.

하지만 Tool Metadata 자체를 Server 중심으로 관리할 수 있다는 점은 분명한 차이였습니다.

## 실제 stdio Transport

DAY12에서는 같은 Python Process 안에서 in-memory Client로 MCP protocol을 테스트했습니다.

DAY13에서는 실제 stdio subprocess까지 연결했습니다.

```text
Process A
MCP Client

↓ stdin / stdout

Process B
python -m backend.app.mcp.server

↓
MCP Server
```

Client에서는 현재 Python interpreter를 그대로 사용했습니다.

```python
StdioServerParameters(
    command=sys.executable,
    args=["-m", "backend.app.mcp.server"],
    ...
)
```

이렇게 함으로써 단순히 Python 함수를 직접 호출한 것이 아니라 실제 Process와 Transport 경계를 통과하는지 확인할 수 있었습니다.

## MCP Client 자체가 Agent는 아니다

MCP를 처음 볼 때 가장 헷갈렸던 부분입니다.

MCP Client와 Agent는 다른 역할입니다.

```text
Agent
= 판단하는 주체

MCP Client
= Server와 통신하는 Adapter
```

구조로 보면:

```text
AI Agent / Host
↓
MCP Client
↓
MCP Server
↓
Tool
```

사람에 비유하면 Agent가 사람이라면 MCP Client는 전화기와 비슷합니다.

전화기가 무엇을 할지 결정하는 것이 아니라 사람이 전화기를 이용해 외부와 통신합니다.

## MCP Server와 Client를 항상 둘 다 만들어야 할까

그렇지는 않습니다.

내 기능을 외부 AI에 제공한다면 Server만 만들 수 있습니다.

```text
기존 MCP Host
↓
내 MCP Server
```

반대로 이미 존재하는 MCP Server를 내 Agent에서 사용하려면 Client만 필요할 수 있습니다.

```text
내 Agent
↓
MCP Client
↓
외부 MCP Server
```

Factory Agent에서는 학습 목적으로 양쪽을 모두 구현했습니다.

```text
DAY12 Server
DAY13 Client
```

그래서 Protocol 양쪽의 역할을 실제 코드로 확인할 수 있었습니다.

## 현재 Factory Agent 구조

현재는 기존 Tool Calling 경로와 MCP 경로를 모두 유지하고 있습니다.

```text
                 ┌→ ToolCallingService → incident_tools
Factory Agent ───┤
                 └→ MCP Client → MCP Server → incident_tools
```

아직 기존 Registry를 제거하지 않았습니다.

MCP가 추가됐다고 바로 기존 실행 경로를 없애기보다는 새로운 연결 계층을 독립적으로 검증한 뒤 통합하는 것이 더 안전하다고 판단했습니다.

## 정리

이번 구현으로 MCP를 다음처럼 이해하게 됐습니다.

```text
LLM
= 추론

Agent
= 판단과 실행 흐름

Tool Calling
= 사용할 Tool 선택

MCP Client
= MCP Server와 통신

MCP Server
= Tool / Resource / Prompt 제공

MCP
= 이 연결을 위한 공통 Protocol
```

MCP는 AI 모델을 더 똑똑하게 만드는 기술이 아닙니다.

대신 AI Agent가 외부 기능과 데이터를 **일관된 방식으로 연결할 수 있게 만드는 표준 인터페이스 계층**에 가깝습니다.

Factory Agent에서 직접 Server와 Client를 만들어보니 “Tool Calling의 대체 기술”이라기보다 **Tool Calling 아래에서 실제 외부 기능을 연결해주는 표준화 계층**이라는 설명이 가장 잘 맞았습니다.
