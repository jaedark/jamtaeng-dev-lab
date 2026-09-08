---
title: "Factory Agent DAY23~24 — Config & Secrets에서 Cloud Run 배포 준비까지"
description: "Factory Agent의 설정과 Secret을 중앙화하고, Cloud Build·Artifact Registry·Cloud Run·Secret Manager로 이어지는 배포 구조를 만든 DAY23~24 구현 기록입니다."
publishedAt: 2026-09-08
tags: ["AI", "Agent", "FastAPI", "Config", "Secrets", "Cloud Run", "Google Cloud", "Docker", "Factory Agent"]
draft: false
---

Factory Agent의 기능 자체는 DAY20을 지나면서 꽤 많이 쌓였습니다.

Agent Loop, Tool Calling, Multi-Agent, Memory, Guardrail, Human Approval, Evaluation, Observability, Retry와 Circuit Breaker까지 들어간 상태였습니다.

그런데 실제 배포를 생각하면 기능만 많다고 끝이 아니었습니다.

```text
로컬에서는 잘 동작한다
≠
어디서든 같은 설정으로 실행할 수 있다
≠
Cloud에 안전하게 올릴 수 있다
```

DAY23과 DAY24에서는 이 간극을 줄이는 작업을 진행했습니다.

```text
DAY23
Config & Secrets

DAY24
Cloud Deployment
```

핵심 목표는 다음 한 줄로 정리할 수 있습니다.

> 코드 안에 흩어진 실행 설정을 한 곳으로 모으고, Secret은 코드 밖으로 분리한 뒤, 그 구조를 그대로 Cloud Run까지 연결한다.

## DAY23: 설정을 코드에서 분리하기

DAY23 전에는 여러 실행 설정이 서비스나 모듈 곳곳에 흩어져 있었습니다.

예를 들면 다음과 같습니다.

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

로컬 개발만 할 때는 큰 문제가 없어 보입니다.

하지만 Docker와 Cloud를 생각하면 이야기가 달라집니다.

환경마다 값이 달라질 수 있기 때문입니다.

```text
Local
Docker
Cloud Run
```

이 세 환경에서 같은 코드가 동작하려면 설정을 코드에 직접 박는 대신 외부에서 주입할 수 있어야 합니다.

그래서 `AppSettings`를 중심으로 설정 계층을 만들었습니다.

## AppSettings 중앙화

DAY23 이후 설정 흐름은 다음처럼 바뀌었습니다.

```text
.env / Environment Variable
        ↓
    AppSettings
        ↓
Pydantic Validation
        ↓
Runtime Config
        ↓
Service / Agent / Retrieval
```

주요 설정은 다음 범위까지 포함했습니다.

```text
APP_ENV
FACTORY_AGENT_HOST
FACTORY_AGENT_PORT

GEMINI_API_KEY
GEMINI_MODEL

DATABASE_URL

AGENT_MAX_STEPS
LLM_TIMEOUT_SECONDS
TOOL_TIMEOUT_SECONDS

RETRY_MAX_ATTEMPTS
RETRY_BASE_DELAY_SECONDS
RETRY_MAX_DELAY_SECONDS
RETRY_BACKOFF_MULTIPLIER

CIRCUIT_FAILURE_THRESHOLD
CIRCUIT_RECOVERY_TIMEOUT_SECONDS

EMBEDDING_MODEL
RERANKER_MODEL
RERANKER_TOP_N
RETRIEVAL_TOP_K
```

새 설정 프레임워크를 추가하지 않고 기존 Pydantic 2와 `python-dotenv`를 사용했습니다.

`get_settings()`에는 `@lru_cache(maxsize=1)`를 적용해서 같은 프로세스 안에서는 Settings 객체를 재사용합니다.

테스트에서는 환경변수를 바꾼 뒤:

```python
get_settings.cache_clear()
```

로 다시 읽을 수 있게 했습니다.

## Secret과 일반 Config를 구분

설정 중에서도 모든 값이 같은 성격은 아닙니다.

예를 들어:

```text
GEMINI_MODEL
AGENT_MAX_STEPS
LLM_TIMEOUT_SECONDS
```

같은 값은 일반 설정입니다.

반대로:

```text
GEMINI_API_KEY
```

는 Secret입니다.

그래서 Gemini key는 Pydantic `SecretStr`로 관리했습니다.

중요한 원칙은 다음입니다.

```text
Source Code에 저장하지 않기
.env를 Git에 올리지 않기
Docker Image에 넣지 않기
로그에 출력하지 않기
```

`.env.example`에는 실제 key 대신 빈 placeholder만 둡니다.

```env
GEMINI_API_KEY=
```

실제 값은 실행 환경에서만 주입합니다.

## Gemini Key가 없어도 서버는 시작되게 한 이유

처음에는 `GEMINI_API_KEY`를 무조건 필수값으로 만드는 방법도 생각할 수 있습니다.

하지만 그렇게 하면 API key가 없는 순간 FastAPI 애플리케이션 자체가 시작되지 않습니다.

그러면 다음 기능까지 같이 사용할 수 없습니다.

```text
/health
비 LLM API
Docker HEALTHCHECK
일부 테스트
```

그래서 다음처럼 분리했습니다.

```text
AppSettings 생성
↓
Gemini key 없어도 가능

실제 LLM 호출
↓
require_gemini_api_key()
↓
없으면 ConfigurationError
```

즉 **서버 생존 여부와 외부 LLM 사용 가능 여부를 분리**했습니다.

## DATABASE_URL도 설정화

DB 연결도 같은 방식으로 정리했습니다.

```text
DATABASE_URL
↓
AppSettings
↓
SQLAlchemy Engine
```

기본값은 기존 SQLite를 그대로 유지했습니다.

```text
sqlite:///./factoryops.db
```

그리고 `check_same_thread=False`는 SQLite에만 적용하도록 변경했습니다.

이 구조를 만들어 두면 나중에 PostgreSQL이나 Cloud SQL로 옮길 때 애플리케이션 코드를 대규모로 바꾸지 않고 환경변수만 바꿀 수 있는 경계가 생깁니다.

## DAY21 Runtime 구조와 Settings 연결

DAY21에서 이미 실행 책임을 `AgentExecutionConfig`, `RetryPolicy`, `CircuitBreaker` 등으로 분리해 두었습니다.

DAY23에서는 이 구조가 실제 Settings와 연결됐습니다.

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

형태로 연결했습니다.

이 시점부터 Runtime 정책이 코드 상수에서 환경 설정으로 이동했습니다.

DAY23 전체 테스트 결과는:

```text
230 passed, 1 warning
```

commit은:

```text
79eaed0
feat: centralize app configuration
```

이었습니다.

## DAY24: Cloud Run 배포 구조 만들기

DAY23까지 끝나면 다음 질문은 자연스럽습니다.

> 이 설정 구조를 실제 Cloud에서는 어떻게 사용할까?

DAY24에서는 Google Cloud 기준으로 다음 흐름을 만들었습니다.

```text
Developer
↓
Cloud Build
↓
Docker Image
↓
Artifact Registry
↓
Cloud Run
↓
Factory Agent FastAPI
```

Secret은 별도 경로입니다.

```text
Secret Manager
↓
GEMINI_API_KEY
↓
Cloud Run Container
↓
AppSettings
↓
LlmService
```

즉 DAY23에서 만든 Settings 경계가 DAY24에서 Cloud Secret 주입 지점이 되었습니다.

## Cloud Run의 PORT 처리

Cloud Run에서는 애플리케이션이 플랫폼이 주입하는 `PORT` 환경변수에서 listen해야 합니다.

기존 로컬 실행은:

```text
FACTORY_AGENT_PORT
```

를 사용하고 있었습니다.

그래서 우선순위를 다음처럼 변경했습니다.

```text
PORT
>
FACTORY_AGENT_PORT
>
8000
```

이렇게 하면:

```text
Local
Docker Compose
Cloud Run
```

에서 하나의 실행 코드를 공통으로 사용할 수 있습니다.

Cloud 전용 Dockerfile을 따로 만들지 않은 것도 같은 이유입니다.

## Cloud Build → Registry → Cloud Run

`cloudbuild.yaml`에서는 세 단계로 구성했습니다.

```text
1. Docker build
2. Artifact Registry push
3. Cloud Run deploy
```

Image 경로는 다음 형태입니다.

```text
asia-northeast3-docker.pkg.dev/
PROJECT_ID/
factory-agent/
factory-agent:IMAGE_TAG
```

Image tag는 배포 스크립트에서 Git SHA 앞 12자를 사용하도록 구성했습니다.

`latest` 하나만 사용하는 것보다 어떤 소스에서 만들어진 이미지인지 추적하기 쉽습니다.

Cloud Run 기본 데모 설정은 다음과 같이 잡았습니다.

```text
Region        asia-northeast3
CPU           2
Memory        4Gi
Min Instance  0
Max Instance  1
Concurrency   1
Worker        1
```

## 왜 2 CPU / 4Gi인가

Factory Agent에는 일반 FastAPI 패키지만 있는 것이 아닙니다.

```text
sentence-transformers
transformers
torch
reranker
embedding model
```

같은 ML dependency가 포함되어 있습니다.

그래서 512Mi 같은 작은 메모리를 무작정 지정하기보다 데모 환경에서도 어느 정도 여유 있는 값을 사용했습니다.

이건 최적화된 production sizing이 아니라 현재 dependency 구조를 고려한 초기 배포값입니다.

## 왜 Max Instance 1 / Concurrency 1인가

현재 Factory Agent에는 아직 process-local 상태가 있습니다.

```text
MemoryStore
ApprovalStore
CircuitBreaker
```

Cloud Run이 여러 instance로 확장되면 요청이 서로 다른 instance로 들어갈 수 있습니다.

```text
요청 A → Instance 1
요청 B → Instance 2
```

그러면 두 instance의 Memory/Approval 상태가 서로 다를 수 있습니다.

그래서 현재 데모 구조에서는:

```text
max-instances=1
concurrency=1
```

로 제한했습니다.

하지만 이것을 persistence 해결책으로 보면 안 됩니다.

instance가 재시작되면 process memory는 사라질 수 있기 때문입니다.

즉 이 설정의 의미는:

```text
분산 상태 문제를 줄인다
O

상태를 영구 보존한다
X
```

입니다.

## SQLite도 Cloud에서는 임시 저장소

Cloud Run Container의 로컬 파일 시스템 역시 영구 저장소가 아닙니다.

현재 기본 DB는:

```text
sqlite:///./factoryops.db
```

입니다.

따라서 DAY24 Cloud Run 구조에서 SQLite는:

```text
Demo / Ephemeral DB
```

로만 봐야 합니다.

instance 교체나 revision 변경 뒤에도 데이터가 유지된다고 가정하면 안 됩니다.

향후 production 단계에서는:

```text
Cloud SQL / PostgreSQL
외부 Memory Store
Persistent Approval Store
```

같은 방향이 필요합니다.

## Secret Manager 연결

DAY23에서 Source와 Image에서 Secret을 제거했다면 DAY24에서는 실제 Cloud 주입 경로를 만들어야 합니다.

Secret 이름은:

```text
factory-agent-gemini-api-key
```

를 사용했습니다.

Cloud Run 배포 시:

```text
GEMINI_API_KEY
← Secret Manager 특정 version
```

형태로 연결합니다.

Secret은 `cloudbuild.yaml`이나 Repository에 평문으로 저장하지 않습니다.

Runtime Service Account에도 전체 Secret Manager 권한을 주는 대신 해당 Secret을 읽는 데 필요한 `roles/secretmanager.secretAccessor`만 부여하는 구조로 잡았습니다.

## Cloud Run을 public으로 열지 않은 이유

DAY24에서는:

```text
--no-allow-unauthenticated
```

를 사용했습니다.

즉 기본 배포는 private service입니다.

아직 애플리케이션 자체의 인증 API가 충분히 정리되지 않은 상태에서 Cloud Run을 바로 public으로 여는 것은 좋지 않다고 판단했습니다.

Application-level API 인증과 error contract는 이후 DAY25 Production API에서 별도로 다루도록 역할을 나눴습니다.

## 중요한 사실: 실제 Cloud 배포는 아직 미검증

DAY24에서 가장 중요한 기록 중 하나입니다.

작업 환경에 `gcloud` CLI가 없었습니다.

그래서 실제 다음 작업은 수행하지 못했습니다.

```text
GCP Authentication
Artifact Registry 생성
Cloud Build 실제 실행
Docker Image Push
Cloud Run Revision 생성
Cloud Run URL 확인
실제 /health Cloud Smoke
```

따라서 DAY24 완료의 정확한 의미는:

```text
Cloud Run 배포 코드와 파이프라인 구성 완료
O

실제 GCP 서비스 배포 성공 확인
X
```

입니다.

실행하지 않은 Cloud 작업을 성공했다고 기록하지 않는 것이 중요했습니다.

대신 다음을 검증했습니다.

```text
cloudbuild.yaml 정적 검증
PORT 우선순위
Secret reference
Cloud Run scaling 옵션
PowerShell deploy helper
.gcloudignore
local health test
전체 regression test
```

DAY24 전체 테스트는 Codex 실행 기준:

```text
245 passed, 1 warning
```

commit은:

```text
107329a
feat: add cloud run deployment
```

입니다.

## DAY23과 DAY24를 연결해서 보면

두 DAY를 따로 보면 각각 설정과 배포 작업처럼 보입니다.

하지만 실제로는 하나의 흐름입니다.

```text
Source Code
↓
AppSettings
↓
Environment Variable
↓
Docker Container
↓
Cloud Run

Secret Manager
↓
Environment Variable
↓
AppSettings
↓
Service
```

DAY23에서 설정 경계를 만들지 않았다면 DAY24에서 Cloud Secret과 Runtime Config를 깔끔하게 주입하기 어려웠을 겁니다.

반대로 Cloud 배포를 생각하지 않았다면 Config 중앙화의 필요성이 덜 명확했을 수도 있습니다.

## 현재 Factory Agent의 배포 위치

현재 상태를 과장 없이 정리하면 다음과 같습니다.

```text
Architecture Refactoring   완료
Docker Runtime             완료
Config & Secrets           완료
Cloud Run Deployment Code  완료
Actual Cloud Deployment    미검증
Production API Hardening   다음 단계
```

Cloud에 올릴 수 있는 구조는 만들어졌지만, 아직 완전한 production system은 아닙니다.

남아 있는 핵심 제약은 다음입니다.

```text
Ephemeral SQLite
Process-local Memory
Process-local Approval State
Process-local Circuit Breaker
큰 ML Image
Cold Start 가능성
실제 GCP Smoke 미검증
```

이후 단계에서는 API 인증, readiness, request 제한, 공통 error contract 같은 Production API 경계를 정리한 뒤 실제 End-to-End Scenario를 검증하게 됩니다.

이번 DAY23~24에서 가장 크게 배운 점은 이것입니다.

> Cloud 배포는 Dockerfile 하나를 만드는 작업이 아니라, 설정·Secret·실행 환경·상태 저장 방식을 모두 외부 실행 환경에 맞게 분리하는 과정이다.
