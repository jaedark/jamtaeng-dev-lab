---
title: "FastAPI 백엔드 기본 구조: API, Schema, Service, Repository, ORM 이해하기"
description: "FastAPI 백엔드를 처음 구성할 때 자주 등장하는 API, Pydantic Schema, Service, Repository, ORM, SQLite의 역할과 관계를 정리한 개념 노트"
publishedAt: 2026-08-11
tags: ["Concept", "Backend", "FastAPI", "Python", "Pydantic", "SQLAlchemy", "ORM", "Architecture"]
draft: false
---

FastAPI로 백엔드를 처음 만들면 파일과 용어가 한꺼번에 늘어납니다.

```text
API
Schema
Service
Repository
ORM
Database
```

처음에는 모두 비슷해 보이지만 역할을 나누어 보면 구조가 훨씬 단순해집니다.

## 먼저 전체 흐름

```text
Client
↓
API / Router
↓
Schema Validation
↓
Service
↓
Repository
↓
ORM
↓
Database
```

각 계층은 서로 다른 책임을 가집니다.

## API (Application Programming Interface, 응용 프로그램 인터페이스)

API는 외부 요청이 애플리케이션으로 들어오는 입구입니다.

FastAPI에서는 보통 Router가 URL과 HTTP Method를 정의합니다.

```text
GET /incidents
POST /incidents
GET /incidents/{id}
```

API 계층의 핵심 책임은 다음과 같습니다.

- 요청 받기
- 입력 데이터 전달
- 적절한 Service 호출
- HTTP 응답 반환

비즈니스 로직을 Router 안에 모두 넣기 시작하면 API 코드가 빠르게 복잡해집니다.

## Schema (스키마)

`Schema (스키마)`는 데이터의 모양과 규칙을 정의합니다.

FastAPI에서는 주로 `Pydantic (파이단틱)` 모델을 사용합니다.

예를 들어 장애 생성 요청이라면:

```python
class IncidentCreate(BaseModel):
    equipment_name: str
    symptom: str
    cause: str
```

이 모델은 단순한 Python 클래스가 아니라 입력값의 형식도 검증합니다.

```text
JSON Request
↓
Pydantic Validation
↓
정상 데이터 또는 Validation Error
```

즉 Pydantic Schema는 API와 내부 로직 사이에서 데이터 계약 역할을 합니다.

## Service (서비스 계층)

`Service (서비스 계층)`는 업무 규칙과 실행 흐름을 담당합니다.

예를 들어 장애 등록 기능은 단순히 DB에 INSERT하는 것만이 아닐 수 있습니다.

```text
입력 검증
→ 기존 데이터 확인
→ 장애 생성
→ 후속 처리
→ 결과 반환
```

이런 흐름을 Router가 아니라 Service에 두면 API와 업무 로직을 분리할 수 있습니다.

한 문장으로 정리하면:

```text
API = 요청을 받는다
Service = 무엇을 해야 하는지 결정한다
```

## Repository (리포지토리)

`Repository (리포지토리)`는 데이터 저장소 접근을 감싸는 계층입니다.

예를 들어:

```text
find_all()
find_by_id()
create()
delete()
```

Service가 SQLAlchemy 쿼리 세부사항까지 모두 알아야 한다면 업무 로직과 DB 접근 코드가 강하게 결합됩니다.

Repository를 두면:

```text
Service
↓
Repository Interface
↓
SQLAlchemy / Database
```

형태로 분리할 수 있습니다.

## ORM (Object-Relational Mapping, 객체 관계 매핑)

`ORM (Object-Relational Mapping, 객체 관계 매핑)`은 관계형 데이터베이스의 Table과 Python 객체를 연결하는 방식입니다.

예를 들어 DB에는 다음 Table이 있다고 가정합니다.

```text
incidents
- id
- equipment_name
- symptom
- cause
```

SQLAlchemy ORM에서는 이를 Python Model로 표현합니다.

```python
class Incident(Base):
    id = mapped_column(primary_key=True)
    equipment_name = mapped_column()
    symptom = mapped_column()
```

ORM을 사용하면 SQL 문자열을 직접 작성하는 대신 객체 중심으로 데이터를 다룰 수 있습니다.

```text
Python Object
↕
ORM
↕
Database Row
```

## ORM Model과 Pydantic Schema는 다르다

처음 FastAPI를 공부할 때 특히 헷갈리는 부분입니다.

```text
SQLAlchemy Model
= DB에 어떻게 저장할 것인가?

Pydantic Schema
= API에서 어떤 데이터를 주고받을 것인가?
```

예를 들어 DB에는 내부 관리용 필드가 있어도 API Response에는 노출하지 않을 수 있습니다.

따라서 두 모델을 분리하면 외부 API 계약과 내부 DB 구조를 독립적으로 변경하기 쉬워집니다.

## SQLite란?

`SQLite`는 별도의 DB 서버 프로세스 없이 파일 하나로 사용할 수 있는 관계형 데이터베이스입니다.

작은 PoC나 학습 프로젝트에서는 다음 장점이 있습니다.

- 설치와 운영이 단순함
- 로컬에서 빠르게 사용 가능
- SQL과 ORM 구조 학습 가능
- 실제 데이터 영속화 가능

다만 다중 서버, 높은 동시성, 대규모 운영 환경에서는 PostgreSQL 같은 별도의 DBMS를 고려하게 됩니다.

## Persistence (영속성)

`Persistence (영속성)`는 프로그램이 종료되어도 데이터가 유지되는 성질입니다.

메모리 리스트에 데이터를 저장하면:

```text
Application 종료
→ 데이터 사라짐
```

DB에 저장하면:

```text
Application 종료
→ 다시 시작
→ 데이터 유지
```

백엔드에서 Database를 붙이는 중요한 이유 중 하나입니다.

## Dependency Injection (의존성 주입)

FastAPI에서 DB Session 같은 객체는 `Depends`를 통해 전달하는 경우가 많습니다.

`Dependency Injection (의존성 주입)`은 필요한 객체를 함수 내부에서 직접 생성하지 않고 외부에서 전달받는 설계 방식입니다.

```text
API
↓
DB Session 주입
↓
Service / Repository 사용
```

이 방식은 테스트할 때 실제 객체 대신 Mock이나 Test DB를 주입하기 쉽게 만듭니다.

## 계층을 너무 많이 만드는 것도 정답은 아니다

작은 프로젝트에 무조건 모든 계층을 복잡하게 만들 필요는 없습니다.

중요한 기준은 책임입니다.

```text
Router가 너무 많은 일을 하는가?
Service가 DB 세부 구현까지 알고 있는가?
DB 구조 변경이 업무 로직 전체에 영향을 주는가?
```

이런 문제가 생길 때 계층 분리가 의미를 갖습니다.

## 핵심 용어 정리

| 용어 | 역할 |
|---|---|
| API / Router | 외부 요청을 받는 입구 |
| Pydantic Schema | API 데이터 구조와 검증 |
| Service | 업무 규칙과 실행 흐름 |
| Repository | DB 접근 캡슐화 |
| ORM | 객체와 관계형 DB 매핑 |
| SQLAlchemy | Python ORM / DB Toolkit |
| SQLite | 파일 기반 관계형 DB |
| Persistence | 프로그램 종료 후에도 데이터 유지 |
| Dependency Injection | 필요한 객체를 외부에서 전달 |

## 한 문장 정리

**FastAPI 백엔드 구조는 요청을 받는 API, 데이터를 검증하는 Schema, 업무 흐름을 담당하는 Service, 저장소 접근을 담당하는 Repository, 그리고 DB를 객체와 연결하는 ORM으로 역할을 나누어 이해하면 쉽습니다.**
