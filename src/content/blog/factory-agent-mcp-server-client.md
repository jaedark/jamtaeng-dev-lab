---
title: "기존 Python Tool을 MCP Server와 Client로 확장한 과정"
description: "Factory Agent의 기존 incident_tools를 재사용해 MCP Server로 노출하고, stdio MCP Client에서 동적 Tool Discovery와 tools/call까지 구현한 DAY12~13 개발 기록입니다."
publishedAt: 2026-08-28
tags: ["AI", "Agent", "MCP", "Architecture", "Python", "Factory Agent"]
draft: false
---

DAY11까지 Factory Agent는 Multi-Agent와 Orchestration까지 구현된 상태였습니다.

하지만 Tool 실행 경로는 여전히 애플리케이션 내부 Python Registry에 묶여 있었습니다.

```text
Agent
↓
ToolCallingService
↓
incident_tools
↓
Service / Repository / DB
```

이 구조 자체는 문제가 없었습니다. 오히려 현재 프로젝트 내부에서는 단순하고 안정적이었습니다.

다만 앞으로 외부 시스템이나 다른 AI Host에서 같은 Tool을 재사용하려면 공통 연결 계층이 필요했습니다.

그래서 DAY12~13에서는 기존 Business Logic은 그대로 두고 **MCP Server와 MCP Client를 Adapter 계층으로 추가**했습니다.

## 목표: 기존 기능을 다시 만들지 않는다

가장 먼저 정한 원칙은 하나였습니다.

> MCP용 장애 검색 로직을 새로 만들지 않는다.

기존 프로젝트에는 이미 다음 Tool이 있습니다.

```text
search_incidents
get_incident
get_equipment_incidents
```

그리고 그 아래에는 이미 검증한 Service와 Repository가 있습니다.

```text
incident_tools
↓
IncidentService / RrfSearchService
↓
Repository
↓
SQLite
```

MCP를 붙인다고 이 로직을 복사하면 같은 기능이 두 군데 생기게 됩니다.

그래서 목표 구조를 다음처럼 잡았습니다.

```text
                 ┌→ 기존 ToolCallingService
incident_tools ──┤
                 └→ MCP Server
```

즉 핵심 로직은 하나이고 Interface만 두 개입니다.

## DAY12: MCP Server 추가

공식 Python MCP SDK `mcp[cli]==2.1.1`을 추가하고 `backend/app/mcp/server.py`를 만들었습니다.

서버 객체는 다음처럼 구성했습니다.

```python
from mcp.server import MCPServer

mcp_server = MCPServer(
    name="Factory Agent MCP Server",
    instructions=(
        "Factory incident search and incident history tools for local "
        "development and integration testing."
    ),
)
```

이후 기존 Python Tool을 MCP Tool로 감쌌습니다.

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

중요한 점은 MCP Tool 안에 검색 로직이 없다는 것입니다.

```text
MCP search_incidents
↓
기존 search_incidents_tool
↓
기존 Service
↓
기존 Repository
```

MCP Server는 Adapter 역할만 합니다.

## DB Session도 Tool 호출 단위로 관리

MCP Tool마다 DB Session을 직접 복사해서 작성하지 않고 공통 wrapper를 만들었습니다.

```python
def _run_with_db(tool_func, **kwargs):
    db = SessionLocal()

    try:
        return tool_func(
            db=db,
            **kwargs,
        )
    finally:
        db.close()
```

이렇게 해서 호출마다 새로운 Session을 만들고 예외가 발생하더라도 `finally`에서 닫도록 했습니다.

전역 Session을 MCP Server가 계속 보유하지 않도록 한 이유는 Server 수명과 DB Session 수명을 분리하기 위해서입니다.

## MCP Tool Schema를 직접 작성하지 않았다

기존 Gemini Tool Calling에서는 FunctionDeclaration과 argument schema를 애플리케이션 코드에서 관리했습니다.

MCP Server에서는 Python type hint와 docstring을 기반으로 SDK가 schema를 생성하도록 했습니다.

예를 들어:

```python
def get_incident(
    incident_id: int,
) -> dict:
```

에서 MCP는 `incident_id`가 integer라는 정보를 노출합니다.

DAY12의 `tools/list` 결과에서 실제로 다음 schema를 확인했습니다.

```text
search_incidents
- query: string, required
- top_k: integer, default 3

get_incident
- incident_id: integer, required

get_equipment_incidents
- equipment_name: string, required
```

## DAY12 테스트: in-memory Client

먼저 Server 자체가 MCP Protocol에서 정상적으로 동작하는지 확인했습니다.

```python
async with Client(mcp_server) as client:
    result = await client.list_tools()
```

그리고 실제 Tool 호출도 검증했습니다.

```python
result = await client.call_tool(
    "search_incidents",
    {
        "query": "motor temperature issue",
        "top_k": 3,
    },
)
```

검증한 항목은 다음과 같습니다.

```text
MCP Server 생성
Tool 3개 list
search_incidents call
get_incident call
get_equipment_incidents call
invalid argument rejection
```

전체 테스트는 기존 83개에서 다음으로 증가했습니다.

```text
89 passed, 1 warning
```

## MCP v2 결과 형식에서 만난 첫 문제

Tool 호출 결과를 테스트하면서 예상과 다른 부분이 있었습니다.

SDK의 `CallToolResult`가 단순 list나 dict가 아니라 다음 정보를 함께 가지고 있었습니다.

```text
structured_content
content
is_error
```

특히 list 결과는 다음처럼 감싸질 수 있었습니다.

```python
structured_content = {
    "result": [...]
}
```

그래서 테스트에서 SDK 결과 구조를 직접 가정하지 않고 payload를 추출하는 helper를 만들었습니다.

```text
structured_content["result"] 우선
↓
없으면 content[].text JSON parsing
```

이 문제는 DAY13 Client 설계에도 영향을 줬습니다.

SDK의 응답 형태가 애플리케이션 전체로 퍼지면 안 된다고 판단했습니다.

## DAY13: 실제 MCP Client 만들기

DAY12에서는 Server와 같은 프로세스 안에서 in-memory Client를 사용했습니다.

DAY13에서는 실제 stdio transport를 사용했습니다.

구조는 다음과 같습니다.

```text
Test / Application Process
↓
MCPClientService
↓ stdio
별도 Python Process
↓
Factory Agent MCP Server
```

Client의 Server 실행 파라미터는 다음처럼 구성했습니다.

```python
StdioServerParameters(
    command=sys.executable,
    args=["-m", self._server_module],
    env=self._build_server_env(),
    cwd=self._project_root,
)
```

현재 실행 중인 Python interpreter인 `sys.executable`을 사용해서 같은 virtual environment의 MCP SDK와 프로젝트 dependency를 사용할 수 있게 했습니다.

## Tool 목록을 하드코딩하지 않는다

DAY13의 핵심 목표 중 하나였습니다.

다음과 같은 코드는 만들지 않았습니다.

```python
return [
    "search_incidents",
    "get_incident",
    "get_equipment_incidents",
]
```

대신 MCP Server에 `tools/list`를 요청합니다.

```python
result = await client.list_tools()
```

그리고 Server가 반환한 metadata를 내부 모델로 변환했습니다.

```python
class MCPToolDefinition(BaseModel):
    name: str
    description: str | None = None
    input_schema: dict[str, Any]
```

```python
tools = [
    MCPToolDefinition(
        name=tool.name,
        description=tool.description,
        input_schema=tool.input_schema,
    )
    for tool in result.tools
]
```

이제 Client 입장에서는 Tool 정의의 Source of Truth가 MCP Server입니다.

## Tool Discovery 결과를 Cache

발견한 Tool 목록은 연결 동안 Cache하도록 했습니다.

```python
self._tool_cache = tools
```

Tool 호출 시에는 Cache가 없으면 discovery부터 수행합니다.

```python
tools = self._tool_cache or await self.list_tools()
```

그리고 발견되지 않은 Tool은 Client 계층에서 차단합니다.

```python
if tool_name not in {tool.name for tool in tools}:
    raise MCPClientError(
        f"Tool not found: {tool_name}"
    )
```

현재처럼 Server Tool 구성이 실행 중 거의 변하지 않는 환경에서는 이 정도가 충분하다고 판단했습니다.

런타임에 Tool 구성이 자주 바뀌는 구조가 필요해진다면 나중에 refresh 전략을 추가할 수 있습니다.

## SDK 결과를 MCPToolCallResult로 정규화

DAY12에서 확인한 `CallToolResult` 구조를 Agent나 Service가 직접 알게 하고 싶지 않았습니다.

그래서 Client 경계에서 다음 모델로 변환했습니다.

```python
class MCPToolCallResult(BaseModel):
    tool_name: str
    data: Any | None = None
    is_error: bool = False
    error: str | None = None
```

성공하면:

```text
MCP SDK CallToolResult
↓
normalize
↓
MCPToolCallResult(data=...)
```

실패하면:

```text
MCP SDK error content
↓
normalize
↓
MCPToolCallResult(
    is_error=True,
    error="..."
)
```

이렇게 MCP SDK에 대한 의존성을 Client 내부에 가뒀습니다.

## Error를 두 종류로 나눴다

Client 구현에서는 모든 실패를 같은 방식으로 취급하지 않았습니다.

연결 자체나 Protocol 호출이 불가능한 경우는 `MCPClientError`를 발생시킵니다.

```text
MCP client is not connected
Failed to connect to MCP server
Failed to list MCP tools
Tool not found
Failed to call MCP tool
```

반면 Tool이 실제로 호출됐지만 argument validation에 실패한 경우에는 MCP의 Tool Result를 유지합니다.

```python
MCPToolCallResult(
    tool_name=tool_name,
    is_error=True,
    error=...,
)
```

즉:

```text
Client / Transport 문제
= Exception

Tool 실행 결과의 실패
= Result.is_error
```

로 경계를 나눴습니다.

## Connection Lifecycle

stdio 방식에서는 Client가 MCP Server subprocess의 생명주기까지 관리합니다.

그래서 `async with`를 지원하도록 했습니다.

```python
async with MCPClientService() as client:
    tools = await client.list_tools()
    result = await client.call_tool(...)
```

내부 흐름은:

```text
__aenter__
↓
connect
↓
stdio subprocess 시작
↓
MCP session
↓
list/call
↓
__aexit__
↓
close
```

입니다.

`close()`에서는 Client context뿐 아니라 Tool Cache까지 초기화했습니다.

## 실제 subprocess 테스트

DAY13에서는 in-memory Client만 테스트하지 않았습니다.

실제로 다음 명령과 같은 경로로 Server Process가 실행됩니다.

```text
python -m backend.app.mcp.server
```

그 뒤 Client가 stdio를 통해 연결해서 다음을 검증했습니다.

```text
연결 성공
tools/list 성공
3개 Tool metadata 확인
search_incidents 실제 call
get_incident 실제 call
get_equipment_incidents 실제 call
invalid arguments
unknown tool
close 이후 연결 상태
connect 재호출
```

DAY13 종료 시 전체 테스트는:

```text
100 passed, 1 warning
```

까지 증가했습니다.

## package __init__에서 만난 runpy 경고

DAY13에서 작은 구조 문제도 하나 발견했습니다.

처음 `backend.app.mcp.__init__`에서 다음처럼 Server 객체를 re-export하고 있었습니다.

```python
from backend.app.mcp.server import mcp_server
```

그런데 stdio subprocess를:

```text
python -m backend.app.mcp.server
```

로 실행할 때 package import 과정에서 `server` module이 먼저 로딩될 수 있어서 `runpy` 경고가 발생할 가능성이 있었습니다.

해결은 단순했습니다.

```text
backend.app.mcp.__init__
→ Client 관련 export만 유지

MCP Server
→ backend.app.mcp.server에서 직접 import
```

Server 실행 module과 package initialization의 side effect를 분리한 것입니다.

## 기존 ToolCallingService를 제거하지 않은 이유

MCP Client와 Server가 정상 동작했다고 해서 기존 Tool 경로를 바로 제거하지 않았습니다.

현재 구조는 두 경로가 공존합니다.

```text
기존
Agent
↓
ToolCallingService
↓
incident_tools

신규
MCPClientService
↓
MCP Server
↓
incident_tools
```

둘 다 같은 Business Logic을 사용합니다.

이 단계에서 기존 Registry를 제거하면 MCP 학습이라는 작은 변경이 Agent 전체 아키텍처 변경으로 커집니다.

그래서 DAY12~13은 **MCP 연결 계층 자체를 독립적으로 검증하는 단계**로 제한했습니다.

## DAY12~13에서 바뀐 아키텍처

처음에는:

```text
Agent
↓
ToolCallingService
↓
incident_tools
↓
Service / Repository
```

이었습니다.

이제는:

```text
                         ┌→ ToolCallingService ─────┐
Agent / Application ─────┤                          │
                         └→ MCP Client              │
                               ↓ stdio              │
                           MCP Server               │
                               ↓                    │
                         incident_tools ←───────────┘
                               ↓
                      Service / Repository
```

가 되었습니다.

기능은 그대로인데 **접근 방식이 하나 더 생겼습니다.**

## 이번 구현에서 배운 것

MCP를 붙이는 작업은 새로운 AI 기능을 만드는 작업이 아니었습니다.

오히려 기존 기능의 경계를 정리하는 작업에 가까웠습니다.

```text
Business Logic
= 기존 코드 재사용

MCP Server
= 기능을 표준으로 제공

MCP Client
= 기능을 발견하고 호출

Tool Discovery
= Server에서 metadata 획득

Result Normalization
= SDK 의존성 격리
```

특히 직접 Client와 Server를 모두 구현해보니 MCP의 장점은 “함수를 호출할 수 있다”가 아니라 **Tool 정의와 연결 방식을 표준 인터페이스로 분리할 수 있다는 점**에 있다는 것을 이해할 수 있었습니다.

다음 단계에서는 이 MCP 계층을 실제 외부 시스템이나 산업 데이터에 연결했을 때 어떤 장점이 생기는지 확인할 예정입니다.
