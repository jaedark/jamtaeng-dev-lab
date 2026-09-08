---
title: "Docker 사용법 정리 — Image, Container, Dockerfile, Compose까지 한 번에 이해하기"
description: "Docker를 처음 사용할 때 헷갈리는 Image와 Container의 차이부터 Dockerfile, build, run, volume, environment variable, Docker Compose까지 실습 중심으로 정리한 기술 노트"
publishedAt: 2026-09-08
tags: [Concept, Docker, Container, DevOps, FastAPI]
draft: false
---

Docker를 처음 사용할 때 가장 헷갈렸던 부분은 명령어 자체보다 **Image와 Container가 정확히 무엇인지**였습니다.

`docker build`, `docker run`, `Dockerfile`, `compose.yaml` 같은 단어를 하나씩 외우다 보면 서로 어떤 관계인지 잘 연결되지 않습니다.

그래서 이번 글에서는 Docker를 실제 프로젝트에 적용할 때 필요한 흐름을 기준으로 정리합니다.

```text
소스 코드
+
Dockerfile
↓
docker build
↓
Docker Image
↓
docker run
↓
Container
```

이 흐름만 먼저 이해하면 Docker 명령어들이 훨씬 쉽게 보입니다.

## Docker를 왜 사용하는가

Python이나 FastAPI 프로젝트를 다른 PC나 서버에서 실행한다고 생각해보겠습니다.

Docker가 없다면 보통 다음 작업이 필요합니다.

```text
Python 설치
↓
Python 버전 맞추기
↓
가상환경 생성
↓
패키지 설치
↓
환경변수 설정
↓
실행 명령 입력
```

내 PC에서는 잘 동작해도 서버의 Python 버전이나 패키지 버전이 다르면 문제가 생길 수 있습니다.

Docker는 애플리케이션이 실행되는 환경을 Image로 묶어 이 차이를 줄입니다.

```text
Application Code
+
Runtime
+
Dependency
+
실행 명령
↓
Docker Image
```

다른 환경에서는 Docker만 설치되어 있다면 동일한 Image를 사용해 거의 같은 실행 환경을 재현할 수 있습니다.

## Docker Image와 Container 차이

가장 먼저 구분해야 하는 개념입니다.

### Docker Image

Image는 애플리케이션을 실행하기 위해 필요한 파일과 설정을 묶어 놓은 **실행 템플릿**입니다.

예를 들어 FastAPI 프로젝트 Image에는 다음과 같은 내용이 들어갈 수 있습니다.

```text
Linux Base Image
Python
FastAPI
Uvicorn
SQLAlchemy
Application Source
필요한 Data File
실행 명령
```

Image 자체는 실행 중인 프로세스가 아닙니다.

### Container

Container는 Image를 실제로 실행한 인스턴스입니다.

```text
Docker Image
↓
docker run
↓
Running Container
```

같은 Image로 여러 Container를 만들 수도 있습니다.

```text
factory-agent image
├─ container A
├─ container B
└─ container C
```

다만 애플리케이션이 process memory나 local SQLite처럼 상태를 내부에 저장한다면 무작정 여러 Container로 늘리면 안 됩니다.

## Dockerfile은 무엇인가

`Dockerfile`은 **Docker Image를 어떻게 만들지 정의하는 파일**입니다.

간단한 FastAPI 프로젝트는 다음처럼 구성할 수 있습니다.

```dockerfile
FROM python:3.14.3-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend ./backend

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

각 명령을 보면 역할이 명확합니다.

### FROM

```dockerfile
FROM python:3.14.3-slim
```

Image를 만들 때 사용할 기반 환경입니다.

여기서는 Python 3.14.3이 포함된 slim Linux Image를 사용합니다.

`latest`를 사용하면 나중에 기반 버전이 바뀔 수 있기 때문에 가능한 한 버전을 명시하는 편이 재현성에 유리합니다.

### WORKDIR

```dockerfile
WORKDIR /app
```

Container 내부에서 작업할 기본 디렉터리를 지정합니다.

이후 `COPY`, `RUN`, `CMD`에서 상대 경로를 사용할 때 `/app`을 기준으로 동작합니다.

### COPY

```dockerfile
COPY requirements.txt .
COPY backend ./backend
```

Host의 파일을 Image 안으로 복사합니다.

여기서 dependency 파일을 소스 코드보다 먼저 복사하는 이유가 있습니다.

```text
requirements.txt
↓
pip install
↓
source code COPY
```

Docker는 각 단계를 Layer로 캐시합니다.

소스 코드 한 줄만 바뀌었는데 dependency 설치부터 다시 수행하지 않도록 dependency layer를 앞쪽에 둡니다.

## Docker Layer

Docker Image는 여러 Layer가 쌓인 형태로 만들어집니다.

예를 들어:

```text
Layer 1 : python:3.14.3-slim
Layer 2 : WORKDIR /app
Layer 3 : requirements.txt
Layer 4 : pip install
Layer 5 : application source
Layer 6 : command
```

변경되지 않은 Layer는 다음 build에서 재사용할 수 있습니다.

그래서 Dockerfile 순서를 잘 잡으면 build 시간을 줄일 수 있습니다.

## Docker Image 만들기

Dockerfile이 있는 디렉터리에서 다음 명령을 실행합니다.

```bash
docker build -t factory-agent:latest .
```

옵션의 의미는 다음과 같습니다.

```text
docker build
= Image 생성

-t factory-agent:latest
= Image 이름과 Tag 지정

.
= 현재 디렉터리를 Build Context로 사용
```

생성이 끝나면:

```bash
docker images
```

로 확인할 수 있습니다.

예:

```text
REPOSITORY      TAG       IMAGE ID
factory-agent   latest    abc123...
```

## Container 실행하기

생성한 Image는 `docker run`으로 실행합니다.

```bash
docker run --rm -p 8000:8000 factory-agent:latest
```

여기서 중요한 부분은 `-p`입니다.

```text
-p 8000:8000

Host Port : Container Port
```

Container 내부의 8000번 포트를 내 PC의 8000번 포트와 연결합니다.

그러면 브라우저나 API Client에서 다음 주소로 접근할 수 있습니다.

```text
http://localhost:8000
```

## Container 확인하기

실행 중인 Container는 다음 명령으로 확인합니다.

```bash
docker ps
```

종료된 Container까지 확인하려면:

```bash
docker ps -a
```

을 사용합니다.

Container를 직접 종료하려면:

```bash
docker stop <container-name-or-id>
```

를 사용합니다.

## --rm 옵션

```bash
docker run --rm ...
```

`--rm`은 Container가 종료되면 해당 Container를 자동으로 삭제하라는 의미입니다.

개발 중 일회성 테스트에 유용합니다.

Image까지 삭제되는 것은 아닙니다.

```text
Container 종료
↓
Container 삭제

Image
→ 그대로 유지
```

## 환경변수 전달하기

API Key 같은 값은 Dockerfile에 직접 넣으면 안 됩니다.

다음과 같은 코드는 피해야 합니다.

```dockerfile
ENV GEMINI_API_KEY=실제키
```

Image에 Secret이 포함될 수 있기 때문입니다.

실행 시점에 환경변수로 전달합니다.

PowerShell 예시는:

```powershell
$env:GEMINI_API_KEY="your-secret"
docker run --rm -p 8000:8000 -e GEMINI_API_KEY=$env:GEMINI_API_KEY factory-agent:latest
```

또는 `.env` 파일이 있다면:

```bash
docker run --rm -p 8000:8000 --env-file .env factory-agent:latest
```

처럼 사용할 수 있습니다.

단 `.env` 파일은 Git에 commit하지 않는 것이 기본입니다.

## .dockerignore

Docker Image를 만들 때 프로젝트의 모든 파일이 Build Context에 들어갈 필요는 없습니다.

`.dockerignore`를 사용하면 불필요한 파일을 제외할 수 있습니다.

예:

```text
.git
.venv
venv
__pycache__
.pytest_cache
.env
.env.*
*.pyc
*.log
factoryops.db
```

특히 다음은 중요합니다.

```text
.env
Secret
Local DB
Git History
```

이런 파일이 Image에 들어가지 않도록 해야 합니다.

## Healthcheck

Container 프로세스가 떠 있다는 것과 애플리케이션이 정상 응답한다는 것은 다릅니다.

그래서 API에는 보통 간단한 Health Endpoint를 둡니다.

FastAPI 예:

```python
@app.get("/health")
def health_check():
    return {"status": "ok"}
```

Dockerfile에서도 Healthcheck를 설정할 수 있습니다.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"]
```

Healthcheck는 가능하면 가볍게 만들어야 합니다.

예를 들어 단순 Healthcheck에서 매번 LLM API를 호출하는 것은 좋은 구조가 아닙니다.

```text
Healthcheck
→ API Process가 요청을 받을 수 있는지 확인

LLM 외부 장애 여부
→ 별도 관측 대상
```

## Docker Compose는 언제 사용하는가

명령줄 옵션이 많아지면 `docker run` 명령이 길어집니다.

예를 들어:

```bash
docker run -p ... -e ... -e ... -v ... image
```

Docker Compose는 이런 실행 구성을 YAML 파일로 관리할 수 있게 해줍니다.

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

실행은:

```bash
docker compose up --build
```

백그라운드에서 실행하려면:

```bash
docker compose up --build -d
```

종료는:

```bash
docker compose down
```

입니다.

## docker run과 docker compose 차이

단순하게 구분하면 다음과 같습니다.

```text
docker run
= 한 번의 Container 실행을 CLI로 설정

docker compose
= Container 실행 설정을 파일로 관리
```

서비스가 하나여도 환경변수와 volume, healthcheck 설정이 많아지면 Compose가 편리합니다.

여러 서비스가 있을 때는 더 유용합니다.

```text
API
DB
Redis
Worker
```

같은 구성을 하나의 `compose.yaml`에서 정의할 수 있습니다.

## Volume이 필요한 이유

Container의 filesystem은 Container를 삭제하면 함께 사라질 수 있습니다.

예를 들어 SQLite DB를 Container 내부에만 저장한다고 가정하면:

```text
Container 생성
↓
factoryops.db 생성
↓
Container 삭제
↓
DB도 사라짐
```

데이터를 유지해야 한다면 Volume이나 외부 Database를 사용해야 합니다.

예:

```yaml
services:
  app:
    volumes:
      - factory_data:/app/data

volumes:
  factory_data:
```

다만 프로젝트의 실제 DB 경로와 write 권한을 확인한 뒤 연결해야 합니다.

## Image 삭제하기

사용하지 않는 Image는 다음처럼 삭제할 수 있습니다.

```bash
docker rmi factory-agent:latest
```

사용하지 않는 Container, Network, Image 등을 정리하려면:

```bash
docker system prune
```

을 사용할 수 있습니다.

하지만 `prune` 계열 명령은 실제로 사용 중이지 않은 리소스를 삭제하므로 무엇이 지워지는지 확인한 뒤 사용하는 편이 안전합니다.

## 자주 사용하는 Docker 명령어

개발하면서 자주 쓰는 명령을 한 번에 정리하면 다음과 같습니다.

```bash
# Image 생성
docker build -t factory-agent:latest .

# Image 목록
docker images

# Container 실행
docker run --rm -p 8000:8000 factory-agent:latest

# 실행 중 Container 확인
docker ps

# 전체 Container 확인
docker ps -a

# Log 확인
docker logs <container>

# Container 종료
docker stop <container>

# Compose 설정 검증
docker compose config

# Compose 실행
docker compose up --build -d

# Compose 상태 확인
docker compose ps

# Compose 종료
docker compose down
```

## Factory Agent에 적용한 구조

Factory Agent에서는 다음 흐름으로 Docker를 적용했습니다.

```text
Host
↓
Docker Container
↓
FastAPI
↓
Agent Runtime
```

Image에는:

```text
Python Runtime
Dependency
Factory Agent Source
필요한 정적 Data
실행 Command
```

를 포함하고, Gemini API Key 같은 Secret은 실행 환경에서 전달하도록 분리했습니다.

또한 현재 MemoryStore, ApprovalStore, CircuitBreaker 일부가 process memory 기반이기 때문에 기본 실행은:

```text
1 Container
1 Process
1 Worker
```

로 제한했습니다.

여기서 중요한 점은 Docker가 애플리케이션 자체의 상태 관리 문제를 해결해 주는 것은 아니라는 것입니다.

Docker는 실행 환경을 재현 가능하게 만들지만:

```text
상태 영속성
분산 세션
Database
Secret Manager
Load Balancing
```

같은 운영 문제는 별도로 설계해야 합니다.

## Docker를 이해할 때 가장 중요한 흐름

처음에는 명령어를 전부 외우기보다 다음 구조만 기억해도 충분합니다.

```text
Dockerfile
= Image 만드는 방법

↓ docker build

Docker Image
= 실행 환경 패키지

↓ docker run

Container
= 실제 실행 인스턴스
```

여기에 프로젝트 규모가 커지면:

```text
Environment Variable
Volume
Docker Compose
Container Registry
Cloud Runtime
```

이 순서로 개념을 확장하면 됩니다.

Factory Agent에서도 Docker 자체가 목표라기보다 이후 Cloud Deployment를 위한 실행 경계를 만드는 용도로 사용했습니다.
