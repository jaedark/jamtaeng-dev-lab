---
title: "Docker 처음부터 사용하기 — Image, Container, Dockerfile, Compose까지 한 번에 정리"
description: "Docker를 처음 사용하는 개발자를 위해 Image와 Container 차이부터 docker build, docker run, Dockerfile, Compose, 환경변수, Healthcheck까지 Factory Agent 예제로 정리했습니다."
publishedAt: 2026-09-08
tags: ["Concept", "Docker", "Container", "DevOps", "FastAPI", "Backend"]
draft: false
---

프로젝트를 개발하다 보면 어느 순간 이런 상황을 만납니다.

```text
내 PC에서는 잘 실행된다.
그런데 다른 PC에서는 안 된다.
```

Python 버전이 다를 수도 있고, 설치된 패키지 버전이 다를 수도 있습니다.

환경변수가 빠졌거나 운영체제 차이 때문에 문제가 생기기도 합니다.

Docker는 이런 **실행 환경 차이를 줄이기 위해 애플리케이션과 실행 환경을 함께 패키징하는 도구**입니다.

Factory Agent 프로젝트에서도 Cloud Deployment를 준비하면서 Docker를 적용했습니다.

이번 글에서는 Docker를 처음 접했을 때 가장 헷갈렸던 개념부터 실제 사용 명령어까지 한 번에 정리해보겠습니다.

## Docker를 한 문장으로 설명하면

Docker를 아주 단순하게 보면 다음과 같습니다.

```text
소스 코드
+
Runtime
+
Dependency
+
실행 설정
↓
Docker Image
↓
Container
```

예를 들어 Python FastAPI 프로젝트라면 보통 다음이 필요합니다.

```text
Python 3.x
FastAPI
Uvicorn
SQLAlchemy
프로젝트 소스 코드
환경 설정
```

Docker는 이 실행 조건을 하나의 Image로 만들어 둡니다.

다른 서버에서는 Docker만 설치되어 있으면 같은 Image를 실행할 수 있습니다.

## Image와 Container의 차이

처음 Docker를 볼 때 가장 먼저 헷갈리는 부분입니다.

### Docker Image

Image는 **실행 환경이 포함된 읽기 전용 패키지**라고 생각하면 됩니다.

```text
factory-agent:latest
```

같은 이름을 가진 Image 안에는 Python Runtime과 애플리케이션 코드 등이 포함될 수 있습니다.

### Docker Container

Container는 Image를 실제로 실행한 인스턴스입니다.

```text
Docker Image
↓ docker run
Container
```

비유하면:

```text
클래스
→ 객체

Docker Image
→ Container
```

정도로 이해하면 편했습니다.

하나의 Image로 Container를 여러 개 만들 수도 있습니다.

```text
factory-agent Image
├─ Container A
├─ Container B
└─ Container C
```

## Dockerfile은 무엇인가

Docker Image를 어떻게 만들지 정의하는 파일이 `Dockerfile`입니다.

즉:

```text
Dockerfile
= Docker Image 제작 설명서
```

이라고 볼 수 있습니다.

FastAPI 프로젝트의 단순한 예시는 다음과 같습니다.

```dockerfile
FROM python:3.14.3-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend ./backend

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

각 명령어를 하나씩 보면 어렵지 않습니다.

## FROM

```dockerfile
FROM python:3.14.3-slim
```

Image의 출발점을 정합니다.

이 경우:

```text
Linux 기반 환경
+
Python 3.14.3
```

이 들어 있는 Image를 기반으로 시작합니다.

`latest`를 쓰기보다 프로젝트가 사용하는 버전을 명시하는 편이 재현성 측면에서 좋습니다.

## WORKDIR

```dockerfile
WORKDIR /app
```

Container 안에서 작업할 기본 디렉터리를 지정합니다.

이후 명령은 기본적으로 `/app` 기준으로 실행됩니다.

## COPY

```dockerfile
COPY requirements.txt .
```

Host PC의 파일을 Image 안으로 복사합니다.

위 명령은:

```text
내 PC requirements.txt
↓
Container /app/requirements.txt
```

라는 의미입니다.

## RUN

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

Image를 만드는 과정에서 실행할 명령입니다.

여기서는 Python dependency를 설치합니다.

중요한 점은 `RUN`과 `CMD`가 다르다는 것입니다.

```text
RUN
= Image를 만들 때 실행

CMD
= Container를 시작할 때 실행
```

## EXPOSE

```dockerfile
EXPOSE 8000
```

Container 애플리케이션이 8000 포트를 사용한다는 것을 명시합니다.

하지만 이것만으로 내 PC에서 `localhost:8000`으로 접근할 수 있는 것은 아닙니다.

Host와 Container 포트를 연결하는 작업은 `docker run -p`에서 합니다.

## CMD

```dockerfile
CMD ["python", "-m", "uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Container가 시작될 때 기본으로 실행되는 명령입니다.

FastAPI 서버를 시작하는 부분입니다.

Container에서는 `localhost`가 아니라 외부 요청을 받을 수 있도록 보통:

```text
0.0.0.0
```

에 bind합니다.

## Docker Image 만들기: docker build

Dockerfile을 만들었다면 실제 Image를 생성합니다.

프로젝트 루트에서:

```bash
docker build -t factory-agent:latest .
```

을 실행합니다.

구조를 보면:

```text
docker build
-t factory-agent:latest
.
```

입니다.

`-t`는 Image 이름과 tag를 지정합니다.

```text
factory-agent
= Image 이름

latest
= tag
```

마지막 `.`은 현재 디렉터리를 build context로 사용한다는 뜻입니다.

Image 목록은 다음 명령으로 확인할 수 있습니다.

```bash
docker images
```

## Container 실행: docker run

Image를 만들었다면 이제 실행합니다.

```bash
docker run --rm -p 8000:8000 factory-agent:latest
```

가장 중요한 부분은:

```text
-p 8000:8000
```

입니다.

형식은:

```text
HOST_PORT:CONTAINER_PORT
```

입니다.

즉:

```text
내 PC 8000
↓
Container 8000
```

으로 연결합니다.

그래서 브라우저에서:

```text
http://localhost:8000
```

으로 Container 안의 FastAPI에 접근할 수 있습니다.

`--rm`은 Container가 종료되면 자동으로 삭제하도록 하는 옵션입니다.

개발 테스트할 때 유용합니다.

## 실행 중인 Container 확인

```bash
docker ps
```

종료된 Container까지 보고 싶다면:

```bash
docker ps -a
```

를 사용합니다.

## Container 중지

```bash
docker stop <container-name-or-id>
```

예를 들어:

```bash
docker stop factory-agent
```

처럼 사용할 수 있습니다.

## Container 이름 지정

매번 자동 생성된 이름을 쓰기 싫다면:

```bash
docker run --name factory-agent-api -p 8000:8000 factory-agent:latest
```

처럼 지정할 수 있습니다.

## 환경변수 전달

API Key 같은 Secret을 Dockerfile 안에 직접 넣으면 안 됩니다.

잘못된 예:

```dockerfile
ENV GEMINI_API_KEY=actual-secret-value
```

이렇게 하면 Secret이 Image layer에 남을 수 있습니다.

대신 실행할 때 전달합니다.

```bash
docker run --rm \
  -p 8000:8000 \
  -e GEMINI_API_KEY=your-key \
  factory-agent:latest
```

PowerShell에서는 보통:

```powershell
docker run --rm `
  -p 8000:8000 `
  -e GEMINI_API_KEY=$env:GEMINI_API_KEY `
  factory-agent:latest
```

처럼 사용할 수 있습니다.

## .env 파일 사용

환경변수가 많아지면 하나씩 `-e`를 붙이는 것도 번거롭습니다.

이럴 때 `.env` 파일을 사용할 수 있습니다.

```text
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-2.5-flash
DATABASE_URL=sqlite:///./factoryops.db
```

그리고:

```bash
docker run --rm -p 8000:8000 --env-file .env factory-agent:latest
```

로 실행할 수 있습니다.

단 `.env`에는 실제 Secret이 들어갈 수 있기 때문에 반드시 `.gitignore`에 넣어야 합니다.

```gitignore
.env
.env.*
!.env.example
```

공유가 필요한 것은 실제 값이 없는 `.env.example`입니다.

## .dockerignore가 필요한 이유

`docker build`를 실행하면 현재 디렉터리의 파일들이 build context로 Docker에 전달됩니다.

불필요한 파일까지 전달하면 build가 느려지고 Image에 들어갈 가능성도 생깁니다.

그래서 `.dockerignore`를 사용합니다.

예:

```text
.git
.venv
venv
__pycache__
.pytest_cache
.env
.env.*
*.log
factoryops.db
```

특히 `.env`를 제외하는 것이 중요합니다.

## Docker Layer Cache

Dockerfile의 순서도 중요합니다.

예를 들어 다음 구조가 좋습니다.

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY backend ./backend
```

Dependency 설치를 소스 복사보다 먼저 합니다.

왜냐하면 Docker는 각 명령을 Layer로 저장하기 때문입니다.

```text
Layer 1: Python
Layer 2: requirements.txt
Layer 3: pip install
Layer 4: source code
```

소스 코드 한 줄만 수정했다면 requirements가 같기 때문에 dependency 설치 Layer를 다시 사용할 수 있습니다.

반대로:

```dockerfile
COPY . .
RUN pip install -r requirements.txt
```

처럼 작성하면 소스가 바뀔 때 dependency 설치 Layer까지 다시 실행될 가능성이 커집니다.

## Docker Compose는 언제 사용하는가

`docker run` 명령이 길어지면 관리하기 어렵습니다.

```text
port
환경변수
volume
healthcheck
여러 container
```

이런 설정을 YAML 파일로 관리하는 것이 Docker Compose입니다.

예:

```yaml
services:
  factory-agent:
    build:
      context: .
    image: factory-agent:latest
    ports:
      - "8000:8000"
    environment:
      GEMINI_API_KEY: "${GEMINI_API_KEY:-}"
      GEMINI_MODEL: "${GEMINI_MODEL:-gemini-2.5-flash}"
```

이제 긴 `docker run` 대신:

```bash
docker compose up --build
```

로 실행할 수 있습니다.

백그라운드 실행은:

```bash
docker compose up --build -d
```

입니다.

## Compose 상태 확인

```bash
docker compose ps
```

로그를 확인하려면:

```bash
docker compose logs
```

실시간으로 보고 싶다면:

```bash
docker compose logs -f
```

를 사용할 수 있습니다.

## Compose 종료

```bash
docker compose down
```

`Ctrl+C`로 서버만 멈추는 것과 달리 Compose가 만든 Container와 Network까지 정리할 때 사용합니다.

## Healthcheck는 왜 필요한가

Container가 실행 중이라고 해서 애플리케이션이 정상이라는 뜻은 아닙니다.

예를 들어 Python Process는 살아 있지만 FastAPI가 요청을 처리하지 못할 수도 있습니다.

그래서 Healthcheck를 둡니다.

FastAPI:

```python
@app.get("/health")
def health_check():
    return {"status": "ok"}
```

Dockerfile에서는:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"]
```

처럼 확인할 수 있습니다.

Factory Agent에서는 Healthcheck 때문에 `curl`이나 `wget`을 추가 설치하지 않고 Python 표준 라이브러리를 사용했습니다.

## Healthcheck에서 LLM을 호출하면 안 되는 이유

Factory Agent는 Gemini API를 사용하지만 `/health`에서는 Gemini를 호출하지 않습니다.

```text
Container 상태
!=
외부 LLM 서비스 상태
```

이기 때문입니다.

만약 Gemini API가 일시적으로 장애가 났다고 Container까지 unhealthy가 되면 실제 장애 원인을 구분하기 어려워집니다.

따라서 기본 Healthcheck는:

```text
API Process가 요청을 받을 수 있는가?
```

정도만 판단합니다.

## Volume은 왜 필요한가

Container filesystem은 기본적으로 Container 수명과 연결됩니다.

예를 들어 Container 안에 SQLite DB를 만들었다면:

```text
Container 삭제
↓
DB도 사라질 수 있음
```

이 데이터를 유지해야 한다면 Volume을 사용합니다.

예:

```yaml
services:
  app:
    volumes:
      - factory-data:/app/data

volumes:
  factory-data:
```

Factory Agent DAY22에서는 기존 상대 SQLite 경로를 유지하기 위해 Volume을 아직 적용하지 않았습니다.

Cloud 단계에서는 persistent database/storage로 이동할 예정입니다.

## 왜 Factory Agent는 worker를 1개만 사용하는가

Factory Agent Docker 설정에서는 Uvicorn worker를 1개로 제한했습니다.

이유는 현재 일부 상태가 process memory에 있기 때문입니다.

```text
MemoryStore
ApprovalStore
CircuitBreaker
```

worker가 2개라면:

```text
요청 1 → Worker A
요청 2 → Worker B
```

가 될 수 있습니다.

그런데 Worker A와 B의 memory는 서로 다릅니다.

그래서 현재 단계에서는:

```text
1 Container
1 Process
1 Worker
```

구조가 더 안전합니다.

추후 Redis나 외부 DB처럼 공유 상태 저장소를 도입하면 multi-worker 확장을 검토할 수 있습니다.

## 자주 사용하는 Docker 명령어 정리

### Image Build

```bash
docker build -t factory-agent:latest .
```

### Image 목록

```bash
docker images
```

### Container 실행

```bash
docker run --rm -p 8000:8000 factory-agent:latest
```

### 환경변수 파일 사용

```bash
docker run --rm -p 8000:8000 --env-file .env factory-agent:latest
```

### 실행 중 Container 확인

```bash
docker ps
```

### 로그 확인

```bash
docker logs <container-id>
```

### Container 중지

```bash
docker stop <container-id>
```

### Compose 실행

```bash
docker compose up --build -d
```

### Compose 상태

```bash
docker compose ps
```

### Compose 로그

```bash
docker compose logs -f
```

### Compose 종료

```bash
docker compose down
```

## Docker를 적용하고 나서 바뀌는 점

Docker 적용 전에는:

```text
서버 준비
↓
Python 설치
↓
가상환경 생성
↓
Dependency 설치
↓
소스 복사
↓
환경 설정
↓
실행
```

이었다면 Docker 적용 후에는:

```text
Docker Image 준비
↓
환경변수 주입
↓
Container 실행
```

으로 실행 경계가 훨씬 명확해집니다.

이 차이가 Cloud Deployment에서 특히 중요합니다.

Cloud Run, ECS, Azure Container Apps 같은 Managed Container 서비스도 결국 핵심 흐름은 비슷합니다.

```text
Source
↓
Docker Image
↓
Container Registry
↓
Managed Runtime
```

## 마지막으로 정리

Docker를 처음 공부할 때는 명령어가 많아 보여 복잡했지만, 실제로 가장 먼저 이해해야 할 것은 몇 가지뿐이었습니다.

```text
Dockerfile
= Image 만드는 방법

docker build
= Image 생성

Docker Image
= 실행 환경 패키지

docker run
= Image로 Container 실행

Container
= 실제 실행 중인 인스턴스

Docker Compose
= Container 실행 설정을 파일로 관리
```

그리고 실무적으로는 여기에 세 가지를 더 기억하면 됩니다.

```text
Secret은 Image에 넣지 않는다.

Container의 데이터가 영구 저장된다고 가정하지 않는다.

Healthcheck는 외부 서비스 전체가 아니라 애플리케이션 생존 상태를 확인한다.
```

Factory Agent에서는 Docker를 단순히 "한번 써보기"로 끝내지 않고, 다음 Cloud Deployment 단계에서 그대로 사용할 수 있는 배포 경계로 만들었습니다.

다음 단계에서는 이 Docker Image를 실제 Container Registry와 Managed Runtime에 올리는 Cloud Deployment 구조를 정리할 예정입니다.
