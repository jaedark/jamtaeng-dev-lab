---
title: "Keyword Search와 Idempotency 핵심 개념: Seed API를 만들며 이해한 것"
description: "Keyword Search, Seed Data, Idempotency, CRUD, ilike 검색, API Test의 개념과 관계를 정리한 백엔드 기술 노트"
publishedAt: 2026-08-13
tags: ["Concept", "Backend", "Search", "Keyword Search", "FastAPI", "Database", "Testing"]
draft: false
---

백엔드에 샘플 데이터를 넣고 검색 기능을 만들다 보면 생각보다 여러 개념이 한꺼번에 등장합니다.

```text
Seed Data
Idempotency
CRUD
Keyword Search
ilike
API Test
```

이번 글은 이 개념들을 한 번에 다시 보기 위한 노트입니다.

## Seed Data (초기 데이터)

`Seed Data (초기 데이터)`는 개발이나 테스트를 위해 미리 넣어두는 기준 데이터입니다.

예를 들어 장애 검색 기능을 개발하려면 DB에 검색할 장애 이력이 먼저 있어야 합니다.

```text
빈 Database
↓
Seed 실행
↓
샘플 Incident 10건 저장
↓
검색 / 테스트 가능
```

Seed Data는 운영 데이터와 다릅니다. 목적은 기능 개발과 재현 가능한 테스트 환경을 만드는 것입니다.

## Idempotency (멱등성)

`Idempotency (멱등성)`는 같은 요청을 여러 번 실행해도 최종 결과가 동일하게 유지되는 성질입니다.

예를 들어 Seed API가 멱등하지 않다면:

```text
1번째 실행 → 10건
2번째 실행 → 20건
3번째 실행 → 30건
```

처럼 중복 데이터가 계속 생길 수 있습니다.

멱등하게 만들면:

```text
1번째 실행 → 10건
2번째 실행 → 여전히 10건
3번째 실행 → 여전히 10건
```

이 됩니다.

즉 `POST` 요청이라고 해서 반드시 비멱등인 것은 아닙니다. API 설계에 따라 같은 요청을 반복해도 같은 상태가 되도록 만들 수 있습니다.

## CRUD란?

`CRUD`는 데이터 처리의 가장 기본적인 네 가지 동작입니다.

```text
Create = 생성
Read   = 조회
Update = 수정
Delete = 삭제
```

HTTP API에서는 흔히 다음과 연결됩니다.

| CRUD | HTTP Method | 예시 |
|---|---|---|
| Create | POST | POST /incidents |
| Read | GET | GET /incidents/1 |
| Update | PUT/PATCH | PATCH /incidents/1 |
| Delete | DELETE | DELETE /incidents/1 |

완전히 일대일 대응하는 규칙은 아니지만 REST API를 이해할 때 기본 틀이 됩니다.

## Keyword Search (키워드 검색)

`Keyword Search (키워드 검색)`는 문자열 자체가 포함되어 있는지를 중심으로 검색하는 방식입니다.

예를 들어 DB에 다음 값이 있다고 가정합니다.

```text
Equipment: Robot-01
Symptom: Robot position deviation detected
```

사용자가 `Robot-01`을 검색하면 문자열이 실제 데이터에 존재하므로 쉽게 찾을 수 있습니다.

하지만:

```text
로봇 위치가 이상해
```

처럼 표현이 달라지면 문자열 검색은 의미를 이해하지 못합니다.

```text
Keyword Search
= 같은 단어 / 문자열을 찾는 데 강함

Semantic Search
= 비슷한 의미를 찾는 데 강함
```

이 차이가 이후 Vector Search를 배우게 되는 이유입니다.

## SQL의 LIKE와 ILIKE

문자열 부분 검색에서는 SQL의 `LIKE`를 자주 사용합니다.

```sql
WHERE symptom LIKE '%motor%'
```

일부 DB에서는 `ILIKE`를 이용해 대소문자를 구분하지 않는 검색을 할 수 있습니다.

SQLAlchemy에서는 DB별 동작 차이를 감싸면서 `ilike()` 같은 표현을 사용할 수 있습니다.

개념적으로는:

```text
검색어: motor
↓
필드에 motor가 포함되는가?
↓
일치하는 Row 반환
```

입니다.

## 여러 필드를 검색하려면 OR 조건을 사용한다

장애 검색에서는 symptom만 검색하기보다 장비명, 공정, 원인, 조치 등 여러 필드를 함께 검색할 수 있습니다.

```text
query
↓
Equipment OR Process OR Symptom OR Cause OR Action
```

SQL에서는 여러 조건을 `OR`로 결합합니다.

```sql
WHERE equipment_name LIKE ...
   OR symptom LIKE ...
   OR cause LIKE ...
```

검색 범위는 넓어지지만 관련성이 낮은 결과도 늘어날 수 있기 때문에 이후 Ranking 개념이 중요해집니다.

## Static Route와 Dynamic Route

FastAPI 같은 Web Framework에서는 URL 순서도 중요할 수 있습니다.

예를 들어:

```text
/incidents/search
/incidents/{incident_id}
```

가 있을 때 `/search`가 `{incident_id}`로 잘못 해석되지 않도록 명확한 Route 설계가 필요합니다.

일반적으로 구체적인 Static Route를 모호한 Dynamic Route보다 명확하게 정의하는 것이 안전합니다.

## API Test (API 테스트)

검색 API를 만들었다면 단순히 브라우저에서 한 번 호출해보는 것만으로는 부족합니다.

테스트에서는 다음 동작을 고정할 수 있습니다.

```text
Seed를 여러 번 실행해도 중복되지 않는가?
검색어가 있으면 예상 결과가 나오는가?
검색어가 없으면 빈 결과를 반환하는가?
기존 CRUD 기능은 여전히 동작하는가?
```

테스트의 목적은 현재 기능 확인뿐 아니라 미래의 변경이 기존 동작을 깨뜨렸는지 확인하는 데 있습니다.

## Keyword Search의 한계가 다음 학습을 만든다

Keyword Search는 단순해서 나쁜 기술이 아닙니다.

오히려 다음 상황에서는 매우 강력합니다.

- 설비 ID
- 알람 코드
- 에러 코드
- 정확한 제품명
- 특정 문자열 검색

하지만 자연어 사용자가 실제 데이터와 다른 표현을 사용하면 한계가 나타납니다.

```text
DB: Motor temperature exceeded threshold
User: 장비가 너무 뜨거워졌어
```

이 문제를 해결하기 위해 Embedding과 Vector Search 같은 의미 기반 검색으로 확장할 수 있습니다.

## 핵심 용어 정리

| 용어 | 의미 |
|---|---|
| Seed Data | 개발/테스트용 초기 데이터 |
| Idempotency | 반복 실행해도 최종 상태가 동일한 성질 |
| CRUD | 생성·조회·수정·삭제 |
| Keyword Search | 문자열 일치 중심 검색 |
| LIKE / ILIKE | SQL 부분 문자열 검색 |
| Static Route | 고정 URL 경로 |
| Dynamic Route | 변수를 포함하는 URL 경로 |
| API Test | API 동작을 자동으로 검증하는 테스트 |

## 한 문장 정리

**Keyword Search는 문자열이 실제 데이터에 존재할 때 강력하고 단순하며, Seed와 Idempotency는 이 검색 기능을 반복해서 개발·테스트할 수 있는 안정적인 환경을 만드는 기본 개념입니다.**
