# Heart Failure — Bayesian A/B Testing with PSM

(가정실험, 일반화 불가능) 심부전 환자들을 **사망 전 5년간 담배를 피운 treat 그룹**과 **담배를 피우지 않은 control 그룹**으로 나눈다고 가정했을 때, 두 그룹의 사망률에 차이가 있는가?

> 세부 EDA, 성향점수(PSM) 매칭 결과, 베이지안 검정 상세 내용은 [docs/DETAILED_ANALYSIS.md](docs/DETAILED_ANALYSIS.md) 참고

---

## 핵심 결과

| 항목 | 결과 |
|---|---|
| treat 그룹(흡연) 사망률 | 0.3125 |
| control 그룹(비흡연, PSM 매칭 후) 사망률 | 0.4167 |
| P(control 사망률 > treat 사망률), 켤레 분포 + 몬테카를로 | 약 93% |
| P(control 사망률 > treat 사망률), MCMC | 약 93% |
| 사망률 차이(treat − control) 95% Credible Interval | [-0.23, 0.03] |

- 이 가정 세계에서는 오히려 **비흡연 그룹의 사망률이 더 높을 가능성이 큰 것**으로 나타남 (약 93%)
- 다만 95% credible interval이 0을 포함하므로, **"차이가 확실하다"기보다 "흡연이 사망에 직접적인 영향을 주지 못했을 가능성"**으로 해석하는 것이 안전함
- 켤레 분포 방식과 MCMC 방식이 같은 결론(약 93%)에 도달 — 같은 모델(동일한 prior, likelihood)을 서로 다른 방법으로 계산한 **계산 결과 교차 확인**이며, 모델 가정 자체에 대한 독립 검증은 아님

## 실습 목적의 프로젝트임을 먼저 밝힙니다

실제로 실험을 위한 표본을 제가 구할 수 없어, 그냥 카글데이터 하나를 가지고 상황을 가정한 가정 실습입니다. 이 프로젝트는 **"흡연이 사망률을 낮춘다"는 결론을 내기 위한 것이 아니라**, 베이지안 AB 테스팅과 인과추론 기법(PSM, 성향점수, conjugate/MCMC 기반 posterior 추정)을 학습하고 적용해보기 위한 실습입니다.

## 데이터

**Heart Failure Clinical Data (Kaggle)** — [Kaggle 링크](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data)

| 변수명 | 설명 |
|---|---|
| age | 나이 |
| anaemia | 빈혈 여부 (0/1) |
| creatinine_phosphokinase | CPK 효소 수치 (mcg/L), 심근/근육 손상 시 상승 |
| diabetes | 당뇨병 여부 (0/1) |
| ejection_fraction | 박출률(%), 심장 수축 시 좌심실이 뿜어내는 혈액의 비율 |
| high_blood_pressure | 고혈압 여부 (0/1) |
| platelets | 혈소판 수치 (kiloplatelets/mL) |
| serum_creatinine | 혈청 크레아티닌 (mg/dL), 신장 기능 지표 |
| serum_sodium | 혈청 나트륨 (mEq/L) |
| sex | 성별 (0/1) |
| smoking | 흡연 여부 (0/1) — **treat/control 구분 기준** |
| time | 추적관찰 기간(일) |
| DEATH_EVENT | 사망 여부 (0/1) — **결과 변수** |

## 데이터의 한계와 대응

- 원래 데이터의 목적은 임상 기록으로 사망 여부를 예측하는 모델을 만드는 것이라, `smoking`은 실제 실험의 처치(treatment) 여부가 아니라 **단순히 흡연자인지 아닌지를 나타내는 변수**입니다. 비흡연자로 기록된 사람이 과거 흡연자였을 가능성도 배제할 수 없습니다. 이 프로젝트에서는 **smoking=1을 "사망 전 5년간 흡연한 treat 그룹", smoking=0을 "흡연하지 않은 control 그룹"으로 가정**합니다.
- 완전 무작위 배치를 입증할 수 없다는 한계에 대응하기 위해 **PSM(성향점수매칭)**을 적용했습니다.

## PSM 적용 방식

공변량(빈혈, CPK, 당뇨, 박출률, 고혈압, 혈소판, 혈청 크레아티닌, 혈청 나트륨, 성별)으로 흡연 여부를 예측하는 로지스틱 회귀의 출력값을 성향점수로 사용하고, K-Nearest-Neighbor로 treat 그룹 표본과 성향점수가 가장 가까운 control 표본을 **1대1 매칭**했습니다. 즉 대조 그룹 중에서 "처치를 받을 만한 사람"을 찾아내는 방식이며, 처치받은 사람의 결과를 처치받지 않았을 때와 직접 비교할 수 없는 현실의 제약을 간접적으로 완화합니다.

## 분석 흐름

1. Kaggle 원본 데이터 로드 및 simple EDA (결측치/이상치 확인)
2. Isolation Forest로 이상치 탐지 및 전체 표본과 특성 비교
3. 공변량 기반 로지스틱 회귀로 성향점수 산출
4. KNN 기반 PSM으로 treat 그룹에 대응하는 control 그룹 재매칭 (각 96명)
5. PSM 이후 두 그룹의 특성 비교 및 매칭 품질 확인
6. ATT(처치군 평균 처치효과) 산출 — 단순 비교로 사망률 차이 확인
7. 베이지안 AB 테스팅 1차: 켤레 관계를 이용한 closed-form posterior 계산 + 몬테카를로 시뮬레이션
8. 베이지안 AB 테스팅 2차: PyMC 기반 MCMC로 posterior 재추정, 1차 결과와 교차 확인
9. Credible Interval 산출 및 최종 결론 도출

## 사용 기법 요약

- **베타 분포**: 0~1 사이 확률의 분포. 알파(가상의 성공 횟수)와 베타(가상의 실패 횟수)로 구성
- **몬테카를로 시뮬레이션**: posterior에서 두 그룹의 사망률을 대량 샘플링해 "한쪽이 더 큰 비율"을 직접 세어 확률을 근사
- **MCMC**: posterior를 직접 정의하기 곤란할 때 샘플을 뽑아 근사하는 알고리즘 (내부 구현은 이 프로젝트의 범위 밖)

## 결론 및 한계

이 가정된 실험 세계 안에서는 **비흡연 그룹의 사망률이 흡연 그룹보다 높을 확률이 약 93%**로 나타났고, 켤레 분포와 MCMC 두 계산 방식이 같은 값을 냈습니다. 다만 사망률 차이의 95% credible interval이 0을 포함하므로, 이 결과를 "흡연이 사망률을 낮춘다"로 해석해서는 안 되며 "흡연 여부가 사망에 직접적인 영향을 주지 못했을 가능성"으로 읽어야 합니다.

- smoking을 임의로 treatment로 가정한 시뮬레이션이며 실제 RCT가 아님
- PSM은 관측된 공변량의 균형만 맞출 뿐, 관측되지 않은 교란변수는 통제하지 못함
- 표본이 그룹당 96명으로 작음
- 성별이 흡연 여부를 거의 결정할 만큼 강한 변수였음(남성 흡연 비율 47%, 여성 4% 이하) — 성향점수가 성별에 크게 의존

## 프로젝트 구조

```
heart-failure-bayesian-ab-test/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   └── DETAILED_ANALYSIS.md      # 상세 EDA, PSM 결과, 베이지안 검정 상세
├── notebooks/
```
