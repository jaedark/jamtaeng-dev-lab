---
title: "Factory Agent를 배포 준비 구조로 바꾼 과정 — Architecture Refactoring, Docker, Config & Secrets"
description: "DAY21~23에서 AgentService 책임 분리, Docker 실행 환경, 중앙 Settings와 Secret 분리를 Factory Agent에 적용한 구현 기록입니다."
publishedAt: 2026-09-08
tags: ["AI", "Agent", "Architecture", "Docker", "Config", "Secrets", "FastAPI", "Factory Agent"]
draft: false
---

DAY20까지 Factory Agent에는 Agent Loop, Tool Calling, Multi-Agent, Memory, Guardrail, Human Approval, Evaluation, Observability, Retry, Circuit Breaker까지 들어갔습니다.

기능만 보면 꽤 많은 것이 완성된 상태였습니다.

그런데 다음 단계가 Cloud Deployment라면 한 가지 문제가 생깁니다.

**기능은 많아졌는데, 실행 구조와 설정 구조가 아직 로컬 개발 환경에 가까웠습니다.**

그래서 DAY21~23에서는 새로운 Agent 기능을 추가하지 않고 배포를 준비하는 방향으로 구조를 정리했습니다.

```text
DAY21
Architecture Refactoring

DAY22
Docker

DAY23
Config & Secrets
```

이번 구간의 목표는 단순했습니다.

```text
기능 추가
X

실행 책임 정리
+ 재현 가능한 실행 환경
+ 환경별 설정 분리
O
```

## DAY21: AgentService를 다시 작게 만들기

DAY20까지 오면서 `AgentService`가 너무 많은 일을 맡고 있었습니다.

대략 다음 책임이 한 클래스에 모여 있었습니다.

```text
AgentService
├─ Agent Loop
├─ LLM 호출
├─ Tool 실행
├─ Retry / Backoff
├─ Circuit Breaker
├─ Observability Event 생성
├─ Runtime 설정
├─ Memory 연결
├─ Guardrail 연결
└─ Approval 연결
```

기능을 빠르게 붙일 때는 한 곳에서 흐름을 보는 것이 편했습니다.

하지만 계속 기능이 늘어나면서 문제가 분명해졌습니다.

```text
LLM Retry 수정
→ AgentService 수정

Tool Retry 수정
→ AgentService 수정

Observability Event 수정
→ AgentService 수정

Timeout 정책 수정
→ AgentService 수정
```

이 구조에서는 Agent Loop 자체를 건드리지 않아도 `AgentService`를 계속 수정해야 합니다.

그래서 DAY21에서는 **AgentService를 orchestration 중심으로 되돌리는 것**을 목표로 잡았습니다.

## ResilientExecutionService 분리

가장 먼저 Retry, Backoff, Circuit Breaker를 별도 실행 계층으로 이동했습니다.

새 흐름은 다음과 같습니다.

```text
AgentService
↓
ResilientExecutionService
├─ call_llm()
└─ execute_tool()
```

`AgentService`는 이제:

```text
무엇을 실행할지
어떤 순서로 진행할지
어떤 상태로 끝낼지
```

를 판단합니다.

반대로 `ResilientExecutionService`는:

```text
실패했을 때 재시도할지
Backoff를 얼마나 줄지
Circuit을 열지
어떤 이벤트를 남길지
```

를 담당합니다.

Tool 실행도 두 층으로 구분했습니다.

```text
ToolCallingService.execute_tool()
= 실제 Tool 실행

ResilientExecutionService.execute_tool()
= Retry-aware wrapper
```

기존 Domain Tool 실행 구조를 바꾸지 않고 실행 정책만 바깥에서 감싸는 방식입니다.

## ObservabilityRecorder 분리

Observability도 비슷한 문제가 있었습니다.

기존에는 `AgentService`에서 직접 `ObservabilityEvent`를 조립하는 코드가 많았습니다.

그래서 다음 구조로 바꿨습니다.

```text
AgentService
↓
ObservabilityRecorder
↓
ObservabilitySink
```

`ObservabilityRecorder`는 `trace_id`, `agent_name`을 가지고 이벤트를 생성해서 Sink로 전달합니다.

덕분에 AgentService 안에서 반복하던 Event payload 조립 코드가 줄었습니다.

## AgentRuntimeContext와 AgentExecutionConfig

실행에 필요한 dependency도 하나의 Runtime Context로 묶었습니다.

```text
AgentRuntimeContext
├─ trace_id
├─ recorder
├─ execution config
├─ circuit breaker
├─ sleep_fn
└─ approval_store
```

그리고 실행 설정은:

```text
AgentExecutionConfig
├─ max_steps
├─ llm_timeout_seconds
├─ tool_timeout_seconds
└─ retry_policy
```

로 정리했습니다.

중요한 점은 이 단계에서 환경변수까지 바로 연결하지 않았다는 것입니다.

DAY21은 책임 분리가 목적이고, 실제 환경별 설정은 DAY23에서 처리하도록 나눴습니다.

## DAY21 결과

리팩토링 후 `AgentService`는 약 996줄에서 약 580줄 수준으로 줄었습니다.

단순히 파일을 나눈 것이 아니라 Retry loop, Circuit 세부 처리, ObservabilityEvent 직접 생성이 빠졌습니다.

전체 테스트는:

```text
203 passed, 1 warning
```

주요 commit:

```text
8c88f89
refactor: separate agent runtime responsibilities
```

이었습니다.

## DAY22: 실행 환경을 Docker Image로 묶기

DAY21까지는 구조를 정리했지만 실행 자체는 여전히 로컬 Python 환경에 의존했습니다.

```text
Python 버전
패키지 버전
로컬 가상환경
실행 명령
```

이 값들이 다른 서버에서도 동일하다고 가정할 수는 없습니다.

그래서 DAY22에서는 Factory Agent를 Docker Image로 패키징했습니다.

Dockerfile의 핵심 구조는 다음과 같습니다.

```text
python:3.14.3-slim
↓
/app
↓
requirements.txt 설치
↓
backend 복사
↓
appuser 비루트 실행
↓
Uvicorn worker 1개
```

## 왜 worker를 1개로 고정했나

일반적인 FastAPI 배포라면 worker를 여러 개 두고 싶을 수 있습니다.

하지만 현재 Factory Agent에는 process memory 기반 상태가 남아 있습니다.

```text
InMemoryMemoryStore
ApprovalStore
CircuitBreaker
```

worker가 여러 개가 되면:

```text
Request A → Worker 1
Request B → Worker 2
```

처럼 요청이 분산될 수 있고 Memory나 Approval 상태가 서로 다르게 보일 수 있습니다.

그래서 현재 Docker 기본 실행은:

```text
1 Container
1 Process
1 Worker
```

로 유지했습니다.

이건 성능 최적화 문제가 아니라 현재 상태 저장 방식에 따른 제약입니다.

## Healthcheck 추가

Container가 살아 있는지 확인하기 위해 기존 `/health` endpoint를 재사용했습니다.

```http
GET /health
```

응답:

```json
{"status":"ok"}
```

Healthcheck에서 Gemini API를 호출하지 않게 했습니다.

외부 LLM 장애 때문에 Container 자체가 unhealthy로 판단되면 운영 진단이 어려워지기 때문입니다.

Docker HEALTHCHECK도 `curl` 같은 추가 패키지를 설치하지 않고 Python 표준 라이브러리 `urllib.request`를 사용했습니다.

## Secret은 Image에 넣지 않기

`.dockerignore`에는 다음 항목을 제외했습니다.

```text
.env
.env.*
.git
venv
cache
local DB
logs
```

특히 다음처럼 Dockerfile 안에 key를 넣는 방식은 사용하지 않았습니다.

```text
ENV GEMINI_API_KEY=...
```

Secret은 Container 실행 시점에 환경변수로 주입하도록 했습니다.

## Docker에서 아직 검증하지 못한 부분

DAY22에서 중요한 제약도 있었습니다.

작업 환경에 Docker CLI / Docker Desktop이 설치되어 있지 않아 실제:

```text
docker build
docker run
docker compose up
```

은 실행하지 못했습니다.

대신 다음을 검증했습니다.

```text
Dockerfile 정적 구조
Compose YAML 파싱
Health API test
Docker runtime 관련 정적 test
전체 pytest
```

따라서 **Docker 설정 구현은 완료했지만 실제 Linux image build/run은 이후 Docker 환경에서 추가 확인이 필요합니다.**

DAY22 전체 테스트는:

```text
206 passed, 1 warning
```

commit은:

```text
65973f9
feat: add docker runtime
```

입니다.

## DAY23: Config와 Secret을 중앙화

Docker까지 만든 다음 남은 문제가 있었습니다.

설정값이 코드 여러 곳에 흩어져 있었습니다.

예를 들면:

```text
GEMINI_MODEL
DATABASE_URL
Agent max_steps
LLM timeout
Tool timeout
Retry 설정
Circuit Breaker 설정
Embedding model
Reranker model
```

이런 값이 각 서비스나 모듈 상수에 있으면 Local, Docker, Cloud 환경에서 설정을 다르게 가져가기 어렵습니다.

그래서 `AppSettings`를 중심으로 설정을 한 곳에 모았습니다.

## AppSettings

현재 `AppSettings`는 다음 설정을 관리합니다.

```text
AppSettings
├─ APP_ENV
├─ FACTORY_AGENT_HOST
├─ FACTORY_AGENT_PORT
│
├─ GEMINI_API_KEY
├─ GEMINI_MODEL
│
├─ DATABASE_URL
│
├─ AGENT_MAX_STEPS
├─ LLM_TIMEOUT_SECONDS
├─ TOOL_TIMEOUT_SECONDS
│
├─ RETRY_*
├─ CIRCUIT_*
│
├─ EMBEDDING_MODEL
├─ RERANKER_MODEL
├─ RERANKER_TOP_N
└─ RETRIEVAL_TOP_K
```

새로운 설정 라이브러리를 추가하지 않고 기존 Pydantic 2와 `python-dotenv`를 사용했습니다.

설정 로딩은:

```text
.env / Environment
↓
AppSettings.from_environment()
↓
Pydantic validation
↓
get_settings()
```

순서입니다.

`get_settings()`에는 `@lru_cache(maxsize=1)`를 적용했습니다.

프로세스 실행 중에는 설정 객체를 재사용하고, 테스트에서는 `get_settings.cache_clear()`로 환경변수 변경을 다시 읽을 수 있게 했습니다.

## Gemini API Key는 Optional로 로드

이번 단계에서 가장 신경 쓴 부분입니다.

`GEMINI_API_KEY`를 Settings 생성 시 무조건 필수로 두면 API key가 없는 환경에서는 FastAPI 자체가 시작되지 않습니다.

그러면:

```text
/health
read-only API
Docker healthcheck
일부 테스트
```

까지 모두 사용할 수 없게 됩니다.

그래서 구조를 다음처럼 만들었습니다.

```text
AppSettings load
↓
GEMINI_API_KEY 없어도 가능

실제 LLM 호출
↓
require_gemini_api_key()
↓
없으면 ConfigurationError
```

즉 key 없이도 서버는 올라오지만 LLM을 실제로 사용하는 순간에는 명확히 실패합니다.

오류 메시지도 Secret 자체를 포함하지 않습니다.

```text
Gemini API key is not configured
```

## SecretStr 사용

Gemini key는 Pydantic `SecretStr`로 관리합니다.

```text
GEMINI_API_KEY
→ SecretStr
```

Database URL도 `repr=False`로 두었습니다.

DB URL에는 향후:

```text
postgresql://user:password@host/db
```

처럼 credential이 포함될 수 있기 때문입니다.

전체 환경변수를 dump하는 debug endpoint도 만들지 않았습니다.

## DATABASE_URL 설정화

기존 DB 연결은 SQLite URL이 코드에 직접 있었습니다.

DAY23 이후에는:

```text
DATABASE_URL
↓
AppSettings
↓
SQLAlchemy create_engine
```

흐름으로 바뀌었습니다.

기본값은 그대로:

```text
sqlite:///./factoryops.db
```

를 사용합니다.

또한 `check_same_thread=False`는 SQLite인 경우에만 적용하게 했습니다.

이렇게 해두면 이후 PostgreSQL 같은 외부 DB로 이동할 때도 설정 경계가 이미 만들어져 있습니다.

## AgentExecutionConfig와 연결

DAY21에서 만든 `AgentExecutionConfig`가 DAY23에서 실제 Settings와 연결됐습니다.

```text
Environment
↓
AppSettings
↓
AgentExecutionConfig.from_settings()
↓
Agent Runtime
```

Retry도:

```text
RetryPolicy.from_settings()
```

Circuit Breaker도:

```text
CircuitBreaker.from_settings()
```

형태로 Settings 값을 받아 생성합니다.

즉 DAY21에서 분리한 실행 책임과 DAY23의 설정 책임이 여기서 연결됩니다.

## 명시적 인자가 환경 설정보다 우선

테스트나 특정 실행에서 값을 직접 지정할 수 있는 기존 방식은 유지했습니다.

우선순위는 다음과 같습니다.

```text
Explicit Argument
>
AppSettings
>
Model Default
```

예를 들어 특정 테스트에서 `max_steps=2`를 직접 넘기면 `AGENT_MAX_STEPS=5`보다 우선합니다.

이 구조를 유지해야 테스트와 내부 호출이 환경설정에 과도하게 묶이지 않습니다.

## .env.example 추가

Repository에는 실제 `.env` 대신 `.env.example`만 추가했습니다.

예시는 다음과 같은 형태입니다.

```text
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
DATABASE_URL=sqlite:///./factoryops.db

AGENT_MAX_STEPS=5
LLM_TIMEOUT_SECONDS=15
TOOL_TIMEOUT_SECONDS=5
```

`.gitignore`에서는:

```text
.env
.env.*
!.env.example
```

로 실제 환경 파일은 제외하면서 예제 파일만 추적합니다.

## Compose도 같은 Settings 이름 사용

Docker Compose 역시 별도의 이름 체계를 만들지 않고 동일한 Environment Variable을 사용하도록 맞췄습니다.

```text
Local .env
      │
      ├─ Local Python
      │
      ├─ Docker Compose
      │
      └─ 이후 Cloud Runtime
```

환경만 달라지고 애플리케이션에서 읽는 설정 이름은 같게 만드는 것이 목표였습니다.

## DAY23 결과

Config 전용 테스트 24개를 추가했고 전체 테스트 결과는:

```text
230 passed, 1 warning
```

이었습니다.

commit:

```text
79eaed0
feat: centralize app configuration
```

## DAY21~23 이후 전체 구조

세 DAY를 합치면 배포 준비 흐름이 다음처럼 정리됩니다.

```text
Environment Variables / .env
↓
AppSettings
↓
AgentExecutionConfig / Retry / Circuit / Retrieval Config
↓
FastAPI
↓
AgentService
↓
AgentRuntimeContext
↓
ResilientExecutionService
↓
LLM / Tool
```

그리고 실행 경계는:

```text
Host
↓
Docker Container
↓
FastAPI
↓
Agent Runtime
```

입니다.

DAY21에서는 책임을 분리했고,
DAY22에서는 실행 환경을 묶었고,
DAY23에서는 환경별 설정을 분리했습니다.

세 단계가 따로 떨어진 작업처럼 보이지만 실제로는 하나의 흐름이었습니다.

## 아직 Production이 아닌 이유

Docker와 Config까지 들어갔다고 해서 바로 Production-ready 시스템이 된 것은 아닙니다.

현재 남은 중요한 제약은 다음과 같습니다.

```text
Docker image 실제 build/run 미검증
SQLite persistence 없음
Memory/Approval 일부 process memory 기반
Cloud Secret Manager 미연동
외부 Persistent DB 없음
실제 강제 wall-clock timeout 없음
```

특히 `LLM_TIMEOUT_SECONDS`, `TOOL_TIMEOUT_SECONDS`는 현재 실제 작업을 강제로 끊는 timeout 구현이 아니라 Retry/Observability에서 사용하는 정책 metadata에 가깝습니다.

따라서 이름만 보고 실제 15초 후 요청이 강제 취소된다고 이해하면 안 됩니다.

## 이번 구간에서 가장 크게 배운 점

DAY21~23을 진행하면서 느낀 점은 배포 준비가 단순히 Dockerfile 하나 만드는 작업이 아니라는 것입니다.

```text
코드 책임 분리
↓
실행 환경 고정
↓
환경 설정 외부화
↓
Secret 분리
↓
Cloud 배포
```

순서가 자연스럽게 이어졌습니다.

Agent 시스템도 결국 일반 Backend Application처럼 운영 경계를 가져야 합니다.

LLM과 Tool이 들어간다고 해서 이 기본 원칙이 사라지는 것은 아니었습니다.

다음 DAY24에서는 이제 실제 Cloud Deployment 단계로 넘어갑니다.

목표는:

```text
Docker Image
↓
Container Registry
↓
Managed Runtime
↓
Cloud Secret Injection
↓
Health / Readiness
↓
Public API
```

까지 연결해보는 것입니다.
