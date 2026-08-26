---
title: "Vector Search만 믿지 않고 Hybrid Search와 RRF를 평가한 과정"
description: "Factory Agent 검색 품질을 개선하기 위해 Keyword Search와 Vector Search를 결합하고 RRF, Hit@1, Hit@3, MRR로 실제 비교한 개발 기록입니다."
publishedAt: 2026-08-19
tags: ["AI", "RAG", "Search", "Hybrid Search", "RRF", "Evaluation", "Factory Agent", "Development"]
draft: false
---

RAG를 붙이고 나니 다음 문제는 명확했습니다.

> **LLM보다 먼저, 검색 결과가 정말 맞는지 검증해야 하지 않을까?**

Vector Search는 자연어 표현에 강했지만 설비명, 코드, 식별자처럼 정확한 문자열이 중요한 상황에서는 Keyword Search가 더 유리할 수 있었습니다.

그래서 DAY5에서는 두 검색 방식을 결합하고 실제 Metric으로 비교했습니다.

## 왜 Hybrid Search가 필요했나

예를 들어 다음 두 질의는 성격이 다릅니다.

```text
장비가 너무 뜨거워졌어
```

이런 표현은 의미 검색이 유리합니다.

반면:

```text
Robot-01 위치 문제
```

처럼 정확한 설비명이 포함되면 문자열 일치도 강한 신호가 됩니다.

그래서 다음 구조를 만들었습니다.

```text
Keyword Search
      +
Vector Search
      ↓
Hybrid Search
```

## 처음에는 점수를 직접 합쳤다

가장 단순한 방법은 가중합이었습니다.

```text
Hybrid Score
= Keyword Score × 0.4
+ Vector Score × 0.6
```

구현은 쉬웠지만 바로 문제가 보였습니다.

Keyword Score와 Vector Similarity는 같은 척도가 아닙니다.

```text
Keyword 0.8
Vector 0.8
```

이라는 숫자가 같은 의미를 갖는다는 보장이 없습니다.

이 때문에 가중치를 정하는 기준이 애매했습니다.

## Token 기반 Keyword Score를 추가했다

전체 Query를 그대로 문자열 비교하면 `Robot-01 위치 문제` 같은 문장에서 정확한 설비명 신호를 놓칠 수 있습니다.

그래서 Query를 Token 단위로 나눴습니다.

```text
Robot-01
위치
문제
```

그리고 `Robot-01`처럼 Equipment ID가 정확히 일치하면 높은 Keyword Score를 주도록 했습니다.

제조 시스템에서는 다음 정보가 의미 검색보다 exact match가 중요한 경우가 많다고 판단했습니다.

- Equipment ID
- Alarm Code
- Error Code
- Model Name
- Process ID

## RRF를 추가했다

점수 가중합의 한계를 줄이기 위해 `RRF (Reciprocal Rank Fusion, 역순위 결합)`도 구현했습니다.

RRF는 원래 점수를 합치지 않고 각 검색기의 순위를 이용합니다.

```text
Keyword Search 순위
+
Vector Search 순위
↓
RRF Score
```

개념적으로는:

```text
1 / (k + rank)
```

값을 검색기별로 더합니다.

점수 체계가 다른 Retriever를 결합하기에 더 단순한 구조였습니다.

## 검색 기능보다 Evaluation을 먼저 만들었다

이 단계에서 가장 크게 바뀐 점은 기능 추가보다 **평가 체계**였습니다.

검색 결과를 눈으로 몇 개 확인하는 대신 Ground Truth를 가진 Query Set을 만들고 세 가지 Metric을 계산했습니다.

- `Hit@1`: 정답이 1위에 있는 비율
- `Hit@3`: 정답이 Top 3 안에 있는 비율
- `MRR (Mean Reciprocal Rank, 평균 역순위)`: 정답이 얼마나 앞에 있는지 측정

이제 검색 방식을 이렇게 비교할 수 있게 됐습니다.

```text
Vector Search
vs
Hybrid Search
vs
RRF
```

## 첫 평가 결과가 너무 좋았다

문제는 첫 Evaluation Dataset이 너무 쉬웠다는 것입니다.

Vector와 RRF가 모두 거의 완벽한 결과를 냈습니다.

```text
Hit@1  = 100%
Hit@3  = 100%
MRR    = 1.0
```

처음에는 좋은 결과처럼 보였지만, 사실은 **평가 데이터가 검색 방식의 약점을 드러내지 못한다는 뜻**이었습니다.

그래서 다음 단계에서는 장비명을 직접 노출하지 않고 구어체, 동의어, 증상 중심의 Hard Query를 만들기로 했습니다.

## 테스트

Hybrid Search와 RRF 추가 후 전체 테스트 결과는:

```text
18 passed
```

였습니다.

기존 Vector Search와 RAG 기능을 유지하면서 새로운 검색 계층과 Evaluation Script를 추가했습니다.

## 구현하면서 바뀐 판단 방식

DAY5 이전에는:

```text
이 방식이 더 좋아 보인다
→ 구현
```

에 가까웠습니다.

하지만 이후부터는:

```text
문제 발견
→ 후보 기술 구현
→ 동일 Dataset으로 비교
→ Metric 확인
→ 채택 또는 보류
```

방식으로 바뀌었습니다.

이 변화가 프로젝트에서 꽤 중요했습니다.

## 다음 단계

쉬운 Dataset에서는 차이를 확인하기 어려웠기 때문에 다음 단계에서는 Hard Retrieval Evaluation을 만들고 `Reranker (재순위화 모델)`가 실제로 순위를 개선하는지 실험하기로 했습니다.

## 정리

DAY5의 핵심은 Hybrid Search 자체보다 **검색을 평가 가능한 시스템으로 바꾼 것**이었습니다.

```text
Keyword
+
Vector
↓
RRF
↓
Evaluation
```

그리고 이때부터 Factory Agent에서는 새로운 기술을 단순히 추가하기보다 **실제 Metric으로 검증한 뒤 선택하는 방식**을 기준으로 삼게 됐습니다.
