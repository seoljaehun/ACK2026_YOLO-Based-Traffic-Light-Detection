# Temporal Robustness Evaluation of YOLO-Based Traffic Light Detection under Synthetic Degradations

**합성 열화 조건에서 YOLO 기반 신호등 탐지의 시간적 강건성 평가**

ACK 2026 학술발표대회 · 논문집 33권 2호, pp. 561–564  
최승범, 설재훈, 김동현, 김재원, 오준석, 김영균

[Paper](https://kiss.kstudy.com/Detail/Ar?key=4291033)

## Overview

연속 주행 시퀀스에서 영상 열화에 따른 신호등 탐지 모델의 시간적 강건성(Temporal Robustness)을 비교하는 연구이다.

기존 프레임 단위 탐지 지표를 보완하기 위해 **안정 탐지 개시 곡선의 정규화 면적(AUC5)**과 **적색 신호의 최장 연속 완전 미검출 지속시간 평균(D̄)**을 제안하였다. 동일 조건으로 학습한 YOLOv8n, YOLO11n, YOLO12n을 DTLD 원본 영상 및 안개, 저조도, 모션블러의 9개 합성 열화 조건에서 평가하고, 시퀀스 단위 통계 검정을 통해 모델 간 차이를 분석하였다.

## Problem Statement

<p align="center">
  <a href="Image_Data/temporal-limitation.png"><img src="Image_Data/temporal-limitation.png" width="760" alt="Limitations of frame-level metrics for detection onset and consecutive misses"></a><br>
  <sub>Limitations of frame-level evaluation</sub>
</p>

Precision, Recall, mAP와 같은 프레임 집계 지표는 전반적인 탐지 정확도를 표현하지만, 동일 신호등의 연속적인 탐지 결과가 시간적으로 어떻게 분포하는지는 나타내기 어렵다.

- 탐지 성공 횟수가 같더라도 안정적으로 인식되기 시작하는 시점이 다를 수 있다.
- 미검출 횟수가 같더라도 간헐적으로 발생한 오류와 장시간 연속된 오류는 서로 다른 특성을 가진다.
- 원본 영상에서 탐지 성능이 유사하더라도 영상 열화에 대한 강건성은 다를 수 있다.

따라서 모델의 프레임 단위 성능뿐 아니라, **원본 성능이 유사한 모델들이 열화 조건에서 서로 다른 시간적 강건성을 보이는지** 분석할 필요가 있다.

## Method

### Evaluation Framework

<p align="center">
  <a href="Image_Data/study-overview.png"><img src="Image_Data/study-overview.png" width="760" alt="Overall experiment framework from dataset preparation to sequence-clustered statistics"></a><br>
  <sub>Overall experimental framework</sub>
</p>

세 비교 모델을 동일 데이터 및 학습 조건에서 학습하고, 검증 성능을 기준으로 저장된 모델별 최적 가중치를 고정한다. Clean 영상 및 합성 열화 영상에 대해 프레임별 추론을 수행한 뒤, 정답 Track ID와 타임스탬프를 이용하여 동일 신호등의 결과를 시계열로 구성한다.

Confidence 기준을 충족하는 예측과 정답 Bounding Box를 IoU 내림차순으로 일대일 대응시킨다. IoU가 0.50 이상이고 신호 상태가 일치하는 경우 탐지 성공으로 판정한다. 정답 Track의 인접 관측 간격이 2초를 초과하면 연속 관측의 단절로 처리한다.

Track 구성은 별도 추적 모델의 예측이 아닌 **정답 Track ID 기반의 평가 절차**이며, 이를 통해 두 시간적 지표를 산출한다.

### Stable-Detection Onset (AUC5)

<p align="center">
  <a href="Image_Data/auc5-definition.png"><img src="Image_Data/auc5-definition.png" width="760" alt="Stable detection onset and normalized area under the cumulative onset curve"></a><br>
  <sub>Stable-detection onset and cumulative onset curve</sub>
</p>

각 Track의 최초 관측을 0초로 정렬하고, 다음 조건을 만족하는 판정창을 탐색한다.

- 탐지 성공 기준: Confidence ≥ 0.25, IoU ≥ 0.50, 신호 상태 일치
- 판정창 길이 2초, 최소 3개 관측, 탐지 성공률 80% 이상
- 판정창 전체가 하나의 연속 관측 구간에 포함되어야 함

처음으로 조건을 만족하는 판정창의 **시작 시점**을 $T_i$로 정의한다. 유효 판정창은 존재하지만 안정 탐지 조건을 충족하지 못한 Track은 $T_i=\infty$로 처리한다. $T_i$는 전체 관측이 완료된 뒤 산출한 사후 평가값이며 실시간 안정성 확인 시점과는 구분된다.

시간 $t$까지 안정 탐지가 개시된 Track의 누적 비율은 다음과 같다.

$$
F(t)=\frac{1}{N}\sum_{i=1}^{N}I(T_i\leq t)
$$

$$
\mathrm{AUC5}=\frac{100}{5}\int_0^5 F(t)\,dt
$$

$N$은 유효 판정창을 가진 Track 수, $I(\cdot)$는 지시함수이다. AUC5는 0–100 범위로 정규화되며, 값이 클수록 더 많은 Track에서 안정 탐지가 조기에 개시되었음을 의미한다.

### Complete Red-Miss Duration (D̄)

<p align="center">
  <a href="Image_Data/red-miss-duration.png"><img src="Image_Data/red-miss-duration.png" width="760" alt="Longest complete red miss episode per track and track-level mean"></a><br>
  <sub>Longest consecutive complete Red-miss duration and track-level average</sub>
</p>

정답 상태가 Red인 관측에서 Confidence ≥ 0.25인 Red 예측이 없거나, 모든 해당 예측이 정답 Bounding Box와 전혀 겹치지 않는 경우를 완전 미검출로 판정한다. 즉, Red 예측의 최대 IoU가 0인 상태를 평가하며 일반적인 IoU 0.50 미만의 탐지 실패와 구분된다.

Red 상태가 아닌 관측, 완전 미검출이 아닌 관측 또는 2초를 초과하는 관측 공백에서 연속 구간을 종료한다. 각 Track에서 연속 완전 미검출 구간의 최장 지속시간 $D_i$를 산출하고, 이를 전체 Red Track에 대해 평균한다.

$$
D_i=\max_{e\in E_i}(t_{\mathrm{end}}(e)-t_{\mathrm{start}}(e))
$$

$$
\bar{D}=\frac{1}{N_R}\sum_{i=1}^{N_R}D_i
$$

$E_i$는 해당 Track의 연속 완전 미검출 구간 집합이다. 해당 구간이 없거나 단일 관측으로만 구성된 경우 지속시간은 0초로 처리한다. $N_R$은 Red 관측을 하나 이상 포함한 Track 수이며, D̄가 작을수록 장시간 연속 완전 미검출이 적음을 의미한다.

## Experiments

### Dataset

[DriveU Traffic Light Dataset (DTLD)](https://www.uni-ulm.de/en/in/iui-drive-u/projekte/driveu-traffic-light-dataset/)은 독일 11개 도시의 실제 주행 환경에서 수집된 신호등 데이터셋이다.

<p align="center">
  <a href="Image_Data/dtld-signal-states.png"><img src="Image_Data/dtld-signal-states.png" width="440" alt="Four traffic light states in grayscale DTLD images"></a><br>
  <sub>Red · Yellow · Green · Red-Yellow</sub>
</p>

좌측 카메라 영상(2048×1024)을 사용하며, 16-bit TIFF의 화솟값 범위 0–4095를 동일한 선형 변환으로 8-bit 단일채널 PNG(0–255)로 변환하였다. 연속 프레임의 데이터 누수를 방지하기 위해 주행 경로(Route) 단위로 분할하였다.

<div align="center">

| Split | Routes | Images |
| :--- | :---: | :---: |
| Train | 34 | 32,699 |
| Validation | 4 | 4,035 |
| Test | 5 | 4,244 |

</div>

### Training Setup

YOLOv8n, YOLO11n, YOLO12n의 COCO 사전학습 가중치에서 시작하여 공통 조건으로 학습하였다.

<div align="center">

| Parameter | Configuration |
| :--- | :---: |
| Ultralytics | 8.4.108 |
| Input Size | 1280 × 1280 |
| Batch Size | 4 |
| Optimizer | AdamW |
| Initial Learning Rate | 0.00125 |
| Weight Decay | 0.0005 |
| Max Epochs / Patience | 50 / 10 |
| Random Seed | 42 (Deterministic) |

</div>

나머지 학습 조건은 해당 Ultralytics 버전의 기본값을 사용하였다. 전체 실험 설정은 [paper_experiment.yaml](configs/paper_experiment.yaml)에 정리되어 있다.

### Synthetic Degradation

<p align="center">
  <a href="Image_Data/degradation-conditions.png"><img src="Image_Data/degradation-conditions.png" width="640" alt="Examples of clean, L1, L2 and L3 fog, low-light and horizontal motion blur"></a><br>
  <sub>Synthetic degradation examples: Clean, L1, L2 and L3</sub>
</p>

원본 Test 영상에만 세 종류의 합성 열화를 각각 3단계로 적용하였다.

- **Fog**: 백색 대기광을 혼합하는 단순화된 대기 산란 변환
- **Low-light**: 감마 변환을 통한 영상 밝기 감소
- **Motion Blur**: 모든 원소가 $1/k$인 수평 평균 커널을 이용한 영상 블러

$$
\begin{aligned}
I_{\mathrm{fog}}&=(1-\alpha)I+255\alpha\\
I_{\mathrm{low}}&=255(I/255)^\gamma\\
I_{\mathrm{blur}}&=I*h_k
\end{aligned}
$$

<div align="center">

| Degradation | L1 | L2 | L3 |
| :--- | :---: | :---: | :---: |
| Fog (α) | 0.15 | 0.30 | 0.45 |
| Low-light (γ) | 1.4 | 2.0 | 2.8 |
| Motion Blur (k, px) | 3 | 7 | 11 |

</div>

동일 열화 조건에서는 모든 프레임에 동일한 파라미터를 적용하고, 영상 좌표계와 정답 Label을 유지하였다. 열화별 재학습 없이 고정된 가중치를 사용해 **10개 Test 조건 × 3개 모델**을 평가하였다. L1–L3는 열화 종류별 상대 강도이며, 종류 간 동일한 물리적 심각도를 의미하지 않는다.

### Evaluation Protocol

- **Frame-level Metrics**: Clean Test의 mAP50, mAP50-95
- **Temporal Metrics**: AUC5(434 Tracks / 160 sequences), D̄(198 Tracks / 80 sequences)
- **Statistical Validation**: 동일 교차로 통과 시퀀스 내 Track 간 상관을 고려한 양측 sequence-cluster sign-flip test(100,000회), Holm 다중비교 보정(보정 p < 0.05). 직접 비교와 Clean 대비 변화량 비교는 지표별로 별도 보정하였다.
- **Sensitivity Analysis**: L3의 Confidence(0.10, 0.25, 0.50), IoU(0.30, 0.40, 0.50), 판정창 길이(1, 2, 3초)를 한 번에 하나씩 변경하였다. D̄에서는 Confidence만 변경하였다.

## Results

### Clean Baseline

<div align="center">

| Model | mAP50 ↑ | mAP50-95 ↑ | AUC5 ↑ | D̄ ↓ (s) |
| :--- | :---: | :---: | :---: | :---: |
| YOLOv8n | 0.750 | 0.478 | 71.56 | 1.011 |
| YOLO11n | **0.752** | **0.481** | 70.82 | 0.898 |
| YOLO12n | **0.752** | 0.479 | **71.85** | **0.877** |

</div>

Clean Test에서 두 mAP 지표의 모델 간 차이는 모두 0.004 이내였다. YOLO12n의 두 시간적 지표가 수치상 가장 양호했으나, Holm 보정 후 시간적 지표의 모델 간 차이는 유의하지 않았다.

### Temporal Robustness under Synthetic Degradations

<p align="center">
  <a href="Image_Data/stable-detection-onset-curves.png"><img src="Image_Data/stable-detection-onset-curves.png" width="640" alt="Cumulative stable detection onset curves for the three L3 degradation conditions"></a><br>
  <sub>Stable-detection onset curves under L3 degradations</sub>
</p>

세 모델 모두 열화 강도가 높아질수록 AUC5가 감소하고 D̄가 증가하였다. 최고 강도인 L3에서의 모델별 비교 결과는 다음과 같다.

<div align="center">

**AUC5 (↑)**

| Condition | YOLOv8n | YOLO11n | YOLO12n |
| :--- | :---: | :---: | :---: |
| Fog L3 | 26.58 | **35.70** | 30.83 |
| Low-light L3 | 27.44 | **33.08** | 28.78 |
| Motion Blur L3 | 16.24 | **18.93** | 11.18 |

**D̄ (↓, s)**

| Condition | YOLOv8n | YOLO11n | YOLO12n |
| :--- | :---: | :---: | :---: |
| Fog L3 | 2.817 | **2.259** | 2.706 |
| Low-light L3 | 2.984 | **2.824** | 2.974 |
| Motion Blur L3 | 3.882 | **3.594** | 4.011 |

</div>

YOLO11n은 세 L3 조건에서 두 지표 모두 수치상 가장 양호했다. 반면 Clean에서 두 지표가 수치상 가장 양호했던 YOLO12n은 Motion Blur L3에서 AUC5가 60.67점 감소하고 D̄가 3.134초 증가하여 두 지표의 순위가 역전되었다.

### Statistical Validation & Sensitivity Analysis

- **AUC5**: L3에서 YOLO11n과 다른 두 모델의 직접 비교 6개 중 5개가 유의하였다. 유일한 비유의 비교는 Motion Blur L3의 YOLOv8n과의 차이(2.69점, 보정 p = 0.154)였다.
- **Clean 대비 AUC5 변화량**: 동일한 5개 비교에서 YOLO11n의 감소 폭은 5.34–9.86점 작았으며, 모두 유의하였다.
- **D̄**: Fog 및 Motion Blur에서 YOLO11n은 다른 두 모델보다 0.288–0.558초 짧아 4개 직접 비교 모두 유의하였다. Low-light의 차이는 유의하지 않았다. Clean 대비 증가 폭의 차이는 Fog의 두 비교와 Motion Blur에서 YOLO12n과의 비교에서만 유의하였다.
- **Sensitivity**: AUC5는 21개 설정 모두에서, D̄는 9개 설정 중 8개에서 YOLO11n의 수치상 순위가 가장 양호했다. D̄의 유일한 예외는 Low-light L3, Confidence 0.10에서 YOLO12n이 0.002초 짧은 경우였다. 이는 통계적 유의성 횟수가 아닌 수치상 순위의 일관성을 나타낸다.

[Full temporal results](results/03_temporal_robustness/auc5_and_red_miss_duration_by_condition.csv) · [Sensitivity results](results/04_sensitivity_analysis/) · [Statistical results](results/05_statistical_validation/)

### Discussion

원본의 프레임 단위 탐지 성능만으로 합성 열화 조건에서의 시간적 강건성을 판단하기 어렵다는 것을 확인하였다. 제안한 AUC5와 D̄는 기존 mAP를 대체하는 것이 아니라 연속 주행 환경에서 신호등 탐지 모델의 조기 안정성 및 연속 오류 특성을 비교하고 후보 모델을 선정하기 위한 보완 지표로 활용할 수 있다. 실제 악천후 영상 및 다양한 모델로 평가 범위를 확장하는 연구로 이어질 수 있다.

## Repository Structure

```text
ACK2026_YOLO-Based-Traffic-Light-Detection/
├── configs/                     # 논문 실험 설정
├── experiments/                 # 7단계 실험 코드
│   ├── stage_01_dataset_and_split/
│   ├── stage_02_model_training/
│   ├── stage_03_clean_baseline/
│   ├── stage_04_synthetic_degradation/
│   ├── stage_05_temporal_robustness/
│   ├── stage_06_statistical_validation/
│   └── stage_07_figures/
├── src/                         # 공통 Track 구성 및 시간 지표 코드
├── splits/                      # 주행 경로별 데이터 분할
├── results/                     # 학습·평가·민감도·통계 검정 결과
├── figures/                     # 논문 결과 그림
├── weights/                     # 모델 가중치 관련 자료
├── tests/                       # 평가 지표 및 열화 변환 테스트
├── docs/                        # 코드 맵·검증 문서·참고문헌
├── Image_Data/                  # README 설명 이미지
├── CITATION.cff
└── README.md
```

- [Temporal metric implementation](experiments/stage_05_temporal_robustness/18_compute_auc5_and_red_miss_duration.py): 최종 AUC5 및 Red 완전 미검출 지속시간 계산
- [Sequence-clustered statistics](experiments/stage_06_statistical_validation/20_run_sequence_clustered_sign_flip_tests.py): 모델 간 대응 비교 및 다중비교 보정
- [Code map](docs/CODE_MAP.md) · [Results guide](docs/RESULTS_GUIDE.md)

## Publication & Citation

Seungbeom Choi, **Jaehun Seol**, Donghyun Kim, Jaewon Kim, Junseok Oh, Younggyun Kim. *Temporal Robustness Evaluation of YOLO-Based Traffic Light Detection under Synthetic Degradations.* ACK 2026 학술발표대회 논문집, 33(2), 561–564, 2026. [Paper](https://kiss.kstudy.com/Detail/Ar?key=4291033)

```bibtex
@inproceedings{choi2026temporal,
  title     = {Temporal Robustness Evaluation of YOLO-Based Traffic Light Detection under Synthetic Degradations},
  author    = {Choi, Seungbeom and Seol, Jaehun and Kim, Donghyun and Kim, Jaewon and Oh, Junseok and Kim, Younggyun},
  booktitle = {ACK 2026 학술발표대회 논문집},
  volume    = {33},
  number    = {2},
  pages     = {561--564},
  year      = {2026},
  url       = {https://kiss.kstudy.com/Detail/Ar?key=4291033}
}
```

## References

[Full reference list](docs/REFERENCES.md)
