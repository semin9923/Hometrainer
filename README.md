# 🏋️ HomeTrainer
### 운동 영상 기반 홈트레이닝 자세 평가 시스템

스쿼트와 팔굽혀펴기 영상에서 관절 좌표를 추출하고,
반복 동작별 자세 특징을 분석해 점수와 피드백을 제공하는 팀 프로젝트입니다.

PC에서 영상 파일을 입력해 실행하며, 자세 추정 결과와 동작별 채점 결과를 확인할 수 있습니다.

---

## 🎬 시연 및 시각화

### 스쿼트 관절 시각화
![스쿼트 관절 시각화](./hometrainer-main/tests/squat_animation.gif)

### 팔굽혀펴기 관절 시각화
![팔굽혀펴기 관절 시각화](./hometrainer-main/tests/pushup8.gif)

[시연 자료 더 보기](./hometrainer-main/tests/)

---

## 🛠 사용 기술

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

| 기술 | 사용 목적 |
| :--- | :--- |
| Python | 영상 처리·전처리·채점 파이프라인 구현 |
| MediaPipe BlazePose | 영상 속 인체의 33개 관절 좌표 추출 |
| OpenCV | 영상 읽기 및 색상 변환 |
| NumPy · SciPy | 관절 각도 계산, 보간, 반복 동작 탐지, DTW 정렬 |
| Pandas | 동작별 특징과 채점 결과 관리 |
| Matplotlib · Jupyter Notebook | 스켈레톤 애니메이션, 점수 그래프 및 결과 확인 |

## 1. 프로젝트 개요

홈트레이닝 중 자신의 자세를 확인할 수 있도록,
운동 영상을 분석해 반복 동작별 점수와 자세 특징을 제공하는 프로그램입니다.

영상에서 추출한 관절 좌표를 정규화하고,
사람마다 다른 수행 속도를 DTW로 정렬한 뒤 정상 수행 사례의 특징과 비교합니다.

### 주요 기능

- 스쿼트·팔굽혀펴기 영상의 관절 좌표 추출
- 관절 각도 변화를 이용한 반복 동작 구간 분리
- 체형·위치 차이를 줄이기 위한 좌표 정규화
- DTW 기반 동작 시계열 정렬
- 정상 사례 통계와 규칙을 결합한 0~100점 채점
- 반복 동작별 점수와 기준에서 벗어난 특징 표시

## 2. 시스템 동작 흐름

```mermaid
flowchart TD
    A[운동 영상 입력] --> B[BlazePose 관절 좌표 추출]
    B --> C[저신뢰 좌표 마스킹 및 보간]
    C --> D[골반 중심·몸통 길이 기준 정규화]
    D --> E[관절 각도 기반 반복 동작 분리]
    E --> F[DTW로 기준 동작과 정렬]
    F --> G[관절별 각도 특징 추출]
    G --> H[Mahalanobis 거리 기반 채점]
    G --> I[운동별 규칙 점수 계산]
    H --> J[최종 점수 및 피드백]
    I --> J
```

## 3. 주요 구현 내용

### ① 관절 좌표 추출

MediaPipe의 `PoseLandmarker`를 사용해 영상 프레임마다 33개 관절을 추출합니다.

- 기본 출력: `x`, `y`, `visibility`
- 선택 출력: `z` 좌표 추가
- 자세가 검출되지 않은 프레임은 `NaN`으로 기록
- 검출률이 설정 기준보다 낮으면 오류 메시지 출력

[관련 코드](./hometrainer-main/src/pose_extraction/pose_extractor.py)

### ② 좌표 정규화 및 반복 동작 분리

골반 중앙점을 원점으로 이동시키고, 영상 전체의 몸통 길이 중앙값으로 좌표 크기를 맞춥니다.

이후 스쿼트는 무릎, 팔굽혀펴기는 팔꿈치 각도의 극소점을 찾아 반복 동작을 분리합니다.
짧은 구간을 제외하는 조건도 적용해 과도한 분절을 줄이도록 구성했습니다.

[좌표 정규화](./hometrainer-main/src/preprocessing/coordiante_normalization.py) ·
[반복 동작 분리](./hometrainer-main/src/preprocessing/rep_slicer.py)

### ③ DTW 기반 동작 정렬

같은 운동이라도 내려가는 속도나 최저점에서 머무는 시간이 다를 수 있습니다.

기준 동작의 평균 각도 시계열을 템플릿으로 만들고,
각 반복 동작을 DTW로 정렬해 수행 템포 차이를 보정합니다.

정렬된 동작은 기본 100프레임 길이로 변환합니다.

[관련 코드](./hometrainer-main/src/preprocessing/phase_normalization.py)

### ④ 관절 각도 특징 추출

각 동작에서 다음 특징을 계산합니다.

- 관절별 최소·최대 각도
- 관절 가동범위: 최대 각도 − 최소 각도
- 동작을 10개 구간으로 나눈 구간별 평균 각도

측면 영상에서 가려지는 관절의 영향을 줄이기 위해
좌우 중 관절 검출 신뢰도가 높은 쪽을 선택합니다.

[관련 코드](./hometrainer-main/src/preprocessing/feature_extraction.py)

### ⑤ 통계·규칙 기반 채점

정상 수행 사례에서 평균과 공분산을 계산하고,
새로운 동작이 기준 분포에서 얼마나 벗어나는지 Mahalanobis 거리로 측정합니다.

기준 거리 분포의 95백분위 이내이면 100점을 부여하고,
범위를 벗어나면 거리에 따라 점수를 낮춥니다.

운동별 규칙은 별도로 점수를 계산합니다.

| 운동 | 규칙에서 확인하는 항목 |
| :--- | :--- |
| 스쿼트 | 무릎 굽힘 깊이, 동작 종료 시 무릎 펴짐 |
| 팔굽혀펴기 | 팔꿈치 굽힘·펴짐, 몸통과 다리의 일직선 유지 |

최종 점수는 통계 점수와 규칙 점수 중 큰 값을 사용합니다.
규칙은 통계 점수가 지나치게 낮게 나오는 경우 최소 점수를 보완하는 역할입니다.

[통계 모델](./hometrainer-main/src/scoring_model/reference_stats.py) ·
[거리 기반 채점](./hometrainer-main/src/scoring_model/scorer.py) ·
[규칙 기반 채점](./hometrainer-main/src/scoring_model/rule_based.py)

## 4. 구현 과정에서 고려한 문제

| 문제 | 코드에 반영된 처리 |
| :--- | :--- |
| 관절이 가려져 좌표 신뢰도가 낮아짐 | 저신뢰 좌표 마스킹, 시간축 보간, 신뢰도 높은 쪽 관절 선택 |
| 사람의 위치·크기에 따라 좌표가 달라짐 | 골반 중심 정렬 및 몸통 길이 기준 정규화 |
| 수행 템포 차이가 자세 차이로 반영됨 | DTW 기반 시계열 정렬 |
| 잠깐 멈춘 동작이 여러 반복으로 나뉨 | 극소점 간 최소 간격과 반복 구간 최소 길이 조건 적용 |
| 여러 운동의 특징이 섞여 결측값이 발생함 | 운동별로 전부 결측인 특징 열을 학습에서 제외 |
| 저장된 모델 파일의 핸들이 남음 | `with np.load(...)`로 파일을 닫고 필요한 배열 복사 |

## 5. 저장소 구성

```text
Hometrainer/
├── README.md
└── hometrainer-main/
    ├── Test.ipynb
    ├── score_new_video.ipynb
    ├── test_scoring_model.ipynb
    ├── validate_scoring_model.ipynb
    ├── requirements.txt
    ├── models/
    │   └── pose_landmarker_full.task
    ├── models_test/
    │   ├── pushup_reference.npz
    │   └── squat_reference.npz
    ├── src/
    │   ├── pose_extraction/
    │   ├── preprocessing/
    │   └── scoring_model/
    └── tests/
        └── 영상·GIF·키포인트 자료
```

## 6. 실행 방법

아래 명령은 `hometrainer-main` 폴더에서 실행합니다.

### 환경 준비

```bash
git clone https://github.com/semin9923/Hometrainer.git
cd Hometrainer/hometrainer-main

python -m pip install -r requirements.txt
python -m pip install pandas jupyter
```

`pandas`는 현재 requirements 목록에서 빠져 있지만 전처리·채점 코드에서 사용합니다.

### 영상에서 관절 좌표 추출

```bash
python -m src.pose_extraction.pose_extractor \
  --input tests/pushup_40.mp4 \
  --output data/raw/pushup_demo_keypoints.npy \
  --model models/pose_landmarker_full.task
```

### 기준 데이터 전처리

정상 수행 영상에서 추출한 키포인트를 `data/raw`에 준비한 뒤 실행합니다.

```bash
python -m src.preprocessing.build_dataset \
  --raw-dir data/raw \
  --output-dir data/processed
```

입력 파일명은 `pushup_영상이름_keypoints.npy` 또는
`squat_영상이름_keypoints.npy` 형식을 사용합니다.

### 기준 통계 생성 및 채점

```bash
python -m src.scoring_model.train \
  --processed-dir data/processed \
  --exercise pushup \
  --output-dir models

python -m src.scoring_model.score_reps \
  --processed-dir data/processed \
  --exercise pushup \
  --model-dir models
```

위 채점 명령은 전처리된 특징을 읽어 결과를 출력합니다.
새 영상 평가에는 `score_new_video.ipynb`를 사용합니다.

> 현재 일부 노트북에는 추출기 import가 `blazepose_extractor`로 남아 있습니다.
> 실제 파일명에 맞춰 `src.pose_extraction.pose_extractor`로 수정해야 합니다.
> 기준 모델과 DTW 템플릿은 같은 학습 데이터에서 생성한 것을 함께 사용해야 합니다.

## 7. 현재 범위 및 한계

- PC에서 영상 파일을 분석하는 방식으로 구성했습니다.
- 하드웨어 보드 배포와 모바일 포팅은 수행하지 않았습니다.
- 현재 채점 파이프라인은 주로 2D 관절 각도를 사용하므로 촬영 각도에 영향을 받습니다.
- 신뢰도 높은 한쪽 관절을 선택하므로 좌우 비대칭을 직접 평가하지 않습니다.
- 정상 사례의 양과 다양성에 따라 채점 기준이 달라질 수 있습니다.
- 규칙 점수가 최종 점수를 결정한 경우, 통계 기반 `top_issues`와 실제 점수 결정 이유가 다를 수 있습니다.
- 정확도·FPS·처리 시간에 대한 정량 성능 검증은 별도로 필요합니다.

## 🔗 관련 링크

- [프로젝트 소스 코드](./hometrainer-main/src/)
- [실행·실험 노트북](./hometrainer-main/)
- [시연 자료](./hometrainer-main/tests/)
- [원본 팀 프로젝트 저장소](https://github.com/jeminanda/hometrainer)
