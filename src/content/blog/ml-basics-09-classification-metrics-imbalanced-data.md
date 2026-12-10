---
title: "분류 평가지표: 불량률 1%에서 정확도가 위험한 이유"
description: "혼동 행렬, Precision과 Recall, F1을 직접 계산하고, ROC-AUC는 비슷한데 PR-AUC는 0.665에서 0.296으로 떨어지는 불량률 1% 데이터를 만들어 정확도 0.990의 함정을 확인한 ML 기초 공부 기록 9."
publishedAt: 2026-12-11
tags: [Concept, AI, Machine Learning, Classification, Evaluation Metrics, Manufacturing]
draft: false
---

ML 기초 공부 기록 9다. 8편 마지막에 임계값을 0.5, 0.3, 0.1로 바꿔 가며 잡은 불량, 놓친 불량, 오경보를 세어 봤다. 그때 "전부 정상"이라고만 해도 정확도가 0.900이 나와서 좀 허탈했다. 오늘은 그 숫자들을 제대로 된 이름으로 다시 정리해 봤다. Confusion Matrix (혼동 행렬), Precision (정밀도), Recall (재현율), F1, 그리고 ROC 곡선과 PR 곡선이다.

용어가 한꺼번에 쏟아져서 처음엔 뭐가 뭔지 섞였다. 그래서 8편 모델의 예측 확률을 그대로 가져다 놓고, 하나씩 직접 계산하면서 감을 잡기로 했다.

## 네 칸짜리 표부터

분류 결과는 결국 네 가지 중 하나다. 실제 불량을 불량이라고 하면 TP (True Positive), 정상을 불량이라고 하면 FP (False Positive), 불량을 정상이라고 하면 FN (False Negative), 정상을 정상이라고 하면 TN (True Negative)이다. 이 네 칸을 2x2로 놓은 게 혼동 행렬이다.

여기서 Positive는 "좋다"는 뜻이 아니라 "찾고 싶은 쪽"이라는 뜻이다. 불량을 찾는 문제니까 불량이 Positive다. 이걸 거꾸로 생각하다가 몇 번 꼬였다. 8편 표의 "잡은 불량"이 TP, "놓친 불량"이 FN, "오경보"가 FP였다.

8편에서 학습한 모델을 test 200개(실제 불량 20개)에 그대로 돌렸다.

```text
임계값 0.5  TP  8 FP  4 FN 12 TN 176 | precision 0.667 recall 0.400 F1 0.500
임계값 0.1  TP 18 FP 28 FN  2 TN 152 | precision 0.391 recall 0.900 F1 0.545
```

## Precision과 Recall은 분모가 다르다

Precision = TP / (TP + FP). 모델이 불량이라고 한 것 중 진짜 불량의 비율이다. 임계값 0.5에서 불량이라고 한 12개 중 8개가 맞았으니 0.667이다.

Recall = TP / (TP + FN). 실제 불량 중 모델이 잡아낸 비율이다. 불량 20개 중 8개를 잡았으니 0.400이다.

둘 다 분자는 TP인데 분모가 다르다. Precision은 "모델이 울린 경보" 기준이고, Recall은 "실제 불량" 기준이다. 이렇게 분모로 외우니까 덜 헷갈렸다. 경보를 믿어도 되는지가 Precision, 불량을 얼마나 놓치지 않는지가 Recall이다.

임계값을 0.1로 내리면 Recall은 0.400에서 0.900으로 오르고, Precision은 0.667에서 0.391로 떨어진다. 경보를 많이 울리면 불량은 많이 잡지만 헛경보도 같이 늘어난다. 두 값이 서로 당기는 관계라는 게 숫자로 보였다.

F1은 둘의 조화평균이다. 2 x P x R / (P + R). 산술평균이 아니라 조화평균이라서 한쪽이 아주 낮으면 F1도 같이 낮아진다. 이번 예에서는 0.500과 0.545로 별 차이가 없었다. 그런데 F1은 Precision과 Recall을 똑같이 중요하다고 보는 지표라서, 놓친 불량이 훨씬 비싼 상황이면 F1만 보고 임계값을 고르는 건 맞지 않을 것 같다.

## ROC 곡선: 임계값을 전부 훑어 보기

임계값마다 표를 하나씩 만드는 건 번거롭다. 그래서 임계값을 1에서 0까지 움직이면서 두 값을 찍은 게 ROC 곡선이다. 가로축은 FPR (False Positive Rate) = FP / (FP + TN), 정상 중 오경보 비율이다. 세로축은 TPR (True Positive Rate) = Recall이다.

```text
임계값별 FPR / TPR
  0.90  FPR 0.000  TPR 0.050
  0.50  FPR 0.022  TPR 0.400
  0.30  FPR 0.056  TPR 0.550
  0.10  FPR 0.156  TPR 0.900
  0.05  FPR 0.328  TPR 0.950
```

임계값을 내릴수록 왼쪽 아래에서 오른쪽 위로 올라간다. 이 곡선 아래 넓이가 ROC-AUC다. 1이면 완벽하고, 0.5면 동전 던지기 수준이다.

ROC-AUC를 직접 계산하는 방법을 찾다가 재밌는 해석을 알게 됐다. 불량 하나와 정상 하나를 무작위로 뽑았을 때 불량 쪽 점수가 더 높을 확률과 같다고 한다. 그래서 넓이를 적분하는 대신 쌍을 전부 비교했다.

```python
def roc_auc(y_true, score):
    pos = score[y_true == 1]; neg = score[y_true == 0]
    gt = (pos[:, None] > neg[None, :]).mean()
    eq = (pos[:, None] == neg[None, :]).mean()
    return gt + 0.5 * eq
```

8편 모델은 ROC-AUC 0.927이 나왔다. 꽤 좋아 보인다.

## PR 곡선: 불량 쪽만 보는 그림

PR 곡선은 가로축이 Recall, 세로축이 Precision이다. 넓이는 보통 Average Precision (AP)으로 계산한다. 점수가 높은 순서로 하나씩 내려가면서, 불량을 하나 만날 때마다 그 시점의 Precision을 기록하고 평균 낸다.

```python
def average_precision(y_true, score):
    order = np.argsort(-score)
    ys = y_true[order]
    prec = np.cumsum(ys) / np.arange(1, len(ys) + 1)
    return (prec * ys).sum() / ys.sum()
```

```text
ROC-AUC 0.927 | PR-AUC(AP) 0.665 | 기준선(불량률) 0.100
```

같은 모델인데 PR-AUC는 0.665다. 처음엔 둘 중 하나가 틀린 줄 알았다. 그게 아니라 기준선이 다르다. ROC-AUC는 아무렇게나 찍어도 0.5인데, PR-AUC는 아무렇게나 찍으면 불량률, 여기서는 0.100이 나온다. 그러니 0.665는 0.100에서 출발한 점수로 읽어야 한다.

## 불량률을 1%로 줄여 봤다

제목에 쓴 질문을 확인하고 싶어서 데이터를 하나 더 만들었다. 8편과 같은 온도·압력 구조인데 절편만 낮춰서 불량이 드물게 나오게 했다. Lot 20000개, 14000개로 학습하고 6000개로 테스트했다.

```text
불량률: 0.0106 (불량 211개 / 20000개)
test 6000개 중 불량 59개
모두 정상이라고 하면 정확도: 0.9902
ROC-AUC 0.920 | PR-AUC(AP) 0.296 | 기준선(불량률) 0.0098
임계값 0.50  TP  6 FP    1 FN 53 TN 5940 | precision 0.857 recall 0.102 FPR 0.000
임계값 0.10  TP 28 FP  111 FN 31 TN 5830 | precision 0.201 recall 0.475 FPR 0.019
임계값 0.03  TP 40 FP  392 FN 19 TN 5549 | precision 0.093 recall 0.678 FPR 0.066
```

이 결과를 보고 오늘 공부가 정리됐다.

모델 없이 "전부 정상"이라고 하면 정확도가 0.9902다. 99%가 넘는다. 그런데 불량은 하나도 못 잡는다. 정확도가 위험하다는 게 이런 뜻이었다.

임계값 0.5에서는 Precision 0.857로 경보는 믿을 만한데, 불량 59개 중 6개만 잡았다. Recall 0.102다. 0.03까지 내리면 40개를 잡지만, 경보 432번 중 진짜 불량은 40번이라 Precision이 0.093이다. 경보 10번 중 9번은 헛걸음이다.

ROC-AUC는 0.920으로 불량률 10% 데이터(0.927)와 거의 같다. 반면 PR-AUC는 0.665에서 0.296으로 크게 떨어졌다. 모델 자체의 순서 매기는 능력은 비슷한데, 불량이 드물어지니 같은 FPR이라도 오경보 개수가 훨씬 많아진다. 정상이 5889개나 되니 FPR 0.066이 392개다. ROC는 비율로만 보니 이게 잘 안 드러나고, PR은 Precision으로 바로 드러난다.

그래서 불량이 아주 드문 데이터에서는 ROC-AUC가 좋다고 안심하면 안 되고, PR-AUC와 실제 임계값에서의 Precision, Recall을 같이 봐야 한다는 결론을 남긴다.

## 오늘 남겨 두는 포인트

Positive는 찾고 싶은 쪽이다. 불량 탐지면 불량이 Positive다.

Precision은 경보 기준, Recall은 실제 불량 기준이다. 분자는 둘 다 TP.

임계값을 내리면 Recall은 오르고 Precision은 떨어진다. 어디서 자를지는 놓친 불량과 오경보의 비용으로 정한다.

ROC-AUC의 기준선은 0.5, PR-AUC의 기준선은 불량률이다. 불량률 1% 예제에서 ROC-AUC는 0.920이었지만 PR-AUC는 0.296이었다.

## 오늘 남겨 두는 용어

- Confusion Matrix (혼동 행렬): TP, FP, FN, TN을 2x2로 정리한 표
- Precision (정밀도): 불량이라고 한 것 중 진짜 불량 비율
- Recall (재현율): 실제 불량 중 잡아낸 비율, TPR과 같다
- F1 Score: Precision과 Recall의 조화평균
- FPR (False Positive Rate, 위양성률): 정상 중 오경보 비율
- ROC Curve / ROC-AUC: 임계값별 FPR과 TPR 곡선, 그 아래 넓이
- PR Curve / PR-AUC: 임계값별 Recall과 Precision 곡선, 보통 Average Precision으로 계산
- Class Imbalance (클래스 불균형): 한 범주가 다른 범주보다 훨씬 적은 상황

## 헷갈렸던 것

Recall과 Sensitivity, TPR이 다 같은 말이다. 분야마다 부르는 이름이 달라서 처음엔 다른 지표인 줄 알았다. 반대로 Specificity (특이도)는 TN / (TN + FP)이고, FPR은 1 - Specificity다.

PR-AUC를 사다리꼴로 넓이를 구하면 안 되나. 된다고는 하는데, PR 곡선은 들쭉날쭉해서 사다리꼴로 이으면 너무 낙관적으로 나올 수 있다고 한다. 그래서 Average Precision 방식을 썼다. 이 차이는 더 찾아봐야 한다.

불량률 1% 데이터에서 Precision 0.093이면 모델이 쓸모없는 건가. 꼭 그렇진 않다. 무작위로 뽑으면 Precision이 불량률 0.0098 정도다. 그보다 약 9배 높다. 다만 그 오경보를 감당할 수 있는지는 또 다른 문제다.

## 스스로 점검

불량률 1%에서 "전부 정상" 모델의 Recall은? 0이다. TP가 없으니까. 정확도 0.9902와 같이 보면 정확도만으로는 판단이 안 된다는 게 분명하다.

ROC-AUC가 0.5라는 건? 불량과 정상 점수를 구분하지 못한다는 뜻이다. 쌍을 비교했을 때 불량 점수가 더 높을 확률이 반반이다.

임계값을 0.5에서 0.1로 내렸을 때 F1이 0.500에서 0.545로 조금 올랐다. 그럼 F1이 제일 높은 임계값을 고르면 되나? F1은 FP와 FN을 비슷하게 보는 지표다. 놓친 불량이 훨씬 비싸면 F1 최대점보다 더 낮은 임계값이 맞을 수 있다.

## 다음에 공부할 것

지금까지 모델은 전부 직선 경계였다. 다음에는 Decision Tree (결정나무), Random Forest (랜덤 포레스트), Boosting (부스팅)으로 비선형 관계와 변수 간 상호작용을 잡는 모델을 보고, 오늘 만든 Precision, Recall, PR-AUC로 로지스틱 회귀와 비교해 볼 생각이다. Feature Importance (변수 중요도)를 어디까지 믿어도 되는지도 같이 보고 싶다.

예제 코드는 l9_demo.py로 남겨 뒀다. sklearn 없이 numpy로 직접 계산했다.
