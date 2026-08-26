---
title: "Reranker를 구현하고도 Factory Agent에 채택하지 않은 이유"
description: "Cross Encoder Reranker를 적용한 뒤 Hard Query Evaluation에서 일부 개선과 새로운 Regression을 함께 확인하고 기본 검색 경로에서 제외한 개발 판단을 기록합니다."
publishedAt: 2026-08-19
tags: ["AI", "RAG", "Reranking", "Cross Encoder", "Evaluation", "Factory Agent", "Development"]
draft: false
---

DAY6에서는 검색 정확도를 더 높이기 위해 `Reranker (재순위화 모델)`를 붙였습니다.

처음 예상은 단순했습니다.

> **Retriever가 Top-N 후보를 찾고 Cross Encoder가 다시 정렬하면 검색 품질이 더 좋아지지 않을까?**

실제로 일부 Query는 좋아졌습니다. 하지만 전체 평가 결과를 보고 기본 검색 경로에는 채택하지 않았습니다.

## 먼저 Hard Query를 만들었다

DAY5 평가셋에서는 Vector와 RRF가 너무 쉽게 100%에 가까운 결과를 냈습니다.

그래서 장비명을 직접 노출하지 않고 증상과 구어체 중심으로 10개의 Hard Query를 만들었습니다.

예:

```text
모터 쪽 열이 계속 올라가는데 냉각 계통부터 봐야 할까?
```

이런 Query를 Ground Truth와 함께 평가했습니다.

## Reranking 전 기준선

Hard Query에서 먼저 기존 검색 방식을 평가했습니다.

| 방식 | Hit@1 | Hit@3 | MRR |
|---|---:|---:|---:|
| Vector | 60% | 100% | 0.8000 |
| RRF | 70% | 100% | 0.8500 |

정답을 완전히 놓치는 문제보다 **Top 3 안에는 있지만 1위가 아닌 경우**가 더 많았습니다.

그래서 Ranking Quality를 개선할 여지가 있다고 판단했습니다.

## Cross Encoder를 적용했다

구조는 다음과 같았습니다.

```text
Query
↓
Vector / RRF Retriever
↓
Top 5
↓
Cross Encoder Reranker
↓
Top 3
```

모델은 다음을 사용했습니다.

```text
cross-encoder/mmarco-mMiniLMv2-L12-H384-v1
```

Query와 Incident를 Pair로 넣고 relevance score를 계산했습니다.

## 일부 실패는 실제로 개선됐다

Reranker 적용 후 기존에 2위였던 몇몇 Query가 1위로 올라왔습니다.

```text
Sensor-05  2위 → 1위
Vision-02  2위 → 1위
Sensor-03  2위 → 1위
```

이 결과만 보면 Reranker를 채택하고 싶어집니다.

하지만 전체 Metric을 다시 봐야 했습니다.

## 새로운 Regression이 생겼다

`Regression (회귀)`은 변경 후 기존에 잘 동작하던 결과가 나빠지는 현상입니다.

실제로 다음과 같은 변화가 있었습니다.

```text
Robot-02  1위 → 2위
PLC-01    1위 → 2위
Vision-01 Top 1 → Top 3 밖
```

최종 결과는 다음과 같았습니다.

| 방식 | Hit@1 | Hit@3 | MRR |
|---|---:|---:|---:|
| Vector | 60% | 100% | 0.8000 |
| RRF | 70% | 100% | 0.8500 |
| Vector + Rerank | 70% | 90% | 0.8000 |
| RRF + Rerank | 70% | 90% | 0.8000 |

특히 Hit@3가 `100% → 90%`로 떨어졌습니다.

## Latency 비용도 있었다

Reranking에는 추가 추론 비용이 필요했습니다.

```text
최초 모델 다운로드/로딩  22.4297초
캐시 후 모델 로딩         1.9604초
Hard Evaluation 전체      19.3965초
```

운영에서는 모델을 매번 로딩하지 않도록 최적화하겠지만, Reranking 추론 자체의 비용은 남습니다.

정확도 개선이 확실하다면 감수할 수 있지만 이번 결과에서는 성능까지 떨어졌습니다.

## 그래서 기본 경로에서 제외했다

최종 선택은 RRF였습니다.

```text
Keyword Search
+
Vector Search
↓
RRF
↓
Top-K
↓
RAG
```

Reranker 코드는 실험 자산으로 남겼지만 기본 Pipeline에는 넣지 않았습니다.

## 이 결정이 중요한 이유

이번 단계에서 가장 크게 배운 것은 "더 정교한 모델 = 더 좋은 시스템"이 아니라는 점이었습니다.

```text
새 기술 구현
↓
일부 사례 개선
↓
전체 Metric 확인
↓
Regression 확인
↓
비용 확인
↓
미채택
```

기능을 구현한 것보다 **구현한 기술을 평가 결과 때문에 쓰지 않기로 결정한 과정**이 더 중요한 개발 경험이었습니다.

## 테스트

전체 테스트는:

```text
21 passed
```

를 유지했습니다.

## 정리

Reranker는 실패한 기능이 아니라, 현재 데이터와 평가셋에서 **채택 근거가 부족하다는 것을 확인한 실험**이었습니다.

이후 Retrieval 계층은 RRF 기반으로 고정하고 다음 단계인 Tool Calling으로 이동했습니다.
