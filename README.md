# 외계행성 거주 가능성 예측
### 지구유사지수(ESI) 기반 머신러닝 분석

> 데이터분석 기말 프로젝트 · 인하공업전문대학교 컴퓨터정보공학과 · 손혜지 · 2026.12

<img width="2200" height="1238" alt="slide01_cover" src="https://github.com/user-attachments/assets/0490ea66-176b-484e-8139-4bbac7c07eff" />

행성 크기, 공전주기, 받는 빛의 양 같은 **관측 데이터만으로 지구와 닮은 정도(ESI)를 예측**하고, 거주 가능성이 높은 행성부터 관측할 수 있도록 **우선순위를 제시**하는 프로젝트입니다.

**핵심 결과**
- 랜덤포레스트 회귀로 ESI 예측 **R² 0.97** (선형회귀 0.71 대비 오차 약 1/3)
- **행성 반지름**과 **빛의 양**이 지구 유사도를 결정 (변수 중요도 합 67%)
- 거주 가능 행성은 전체의 약 **1.5%**에 불과

---

## 1. 분석 배경 및 목표

<img width="2200" height="1238" alt="slide04_problem_goal" src="https://github.com/user-attachments/assets/89e585d0-cb1c-4ca5-bd29-e575c5580232" />

- **문제**: 확인된 외계행성은 6,000개를 넘었지만, 거주 가능성을 확인할 정밀 관측(JWST 분광 관측 등)은 시간과 비용이 한정적
- **목표**
  1. 행성·중심별의 수치 데이터로 지구유사도(ESI) 예측
  2. 거주 가능성이 높은 후보 선별
  3. 후속 관측 우선순위 제시

---

## 2. 데이터

- **출처**: [PHL Exoplanet Catalog](https://www.kaggle.com/datasets/chandrimad31/phl-exoplanet-catalog) (Planetary Habitability Laboratory, UPR Arecibo)
- **규모**: 외계행성 4,048개 × 변수 112개 → 전처리 후 **3,721개**

| 구분 | 변수 |
| --- | --- |
| 입력 (행성) | 반지름, 공전주기, 빛의 양(플럭스), 평형온도 |
| 입력 (중심별) | 온도, 질량, 반지름 |
| 출력 (메인) | `P_ESI` 지구유사지수 (0~1) |
| 출력 (보조) | `P_HABITABLE` 0 비거주 / 1 보수적 거주가능 / 2 낙관적 거주가능 |

---

## 3. 분석 과정

### 3.1 데이터 전처리
- **변수 제외**: 결측 과다(행성 질량 60%, 별 종류 66%), 정답 누설(거주가능영역, 온도 등급), 중복·무관 변수
- **결측치 처리**: ESI가 없는 327개 행성 제거, 나머지 빈칸은 중앙값으로 대체
- **로그 변환**: 공전주기(0.09일 ~ 730만 일)와 빛의 양의 극단값 완화

### 3.2 탐색적 데이터 분석 (EDA)

<img width="2200" height="1238" alt="slide10_eda_stats" src="https://github.com/user-attachments/assets/d5ef95ea-9fcc-4422-b029-8f5b0cb8b58e" />

- ESI는 대부분 0.2~0.3에 몰려 있고, 0.8 이상은 15개(0.4%)뿐
- 발견된 행성 대부분은 지구보다 크고, 공전주기가 짧아(중앙값 11.5일) 별에 가깝고, 뜨거움

<img width="2200" height="1238" alt="slide11_correlation" src="https://github.com/user-attachments/assets/386f5a90-7007-4823-b7fa-22d0e1fcdab4" />

- 행성이 클수록, 빛을 많이 받을수록, 뜨거울수록 ESI가 낮아짐 → **"작고 적당히 따뜻한 행성"이 지구와 닮음**
- **다중공선성**: 빛의 양 ↔ 행성 온도 0.95, 공전주기 ↔ 빛의 양 -0.80

### 3.3 모델링
| 모델 | 역할 | 평가 지표 |
| --- | --- | --- |
| 선형회귀 | 비교 기준 (통계 기법) | R², RMSE |
| 랜덤포레스트 회귀 | 메인 (ESI 예측) | R², RMSE |
| 랜덤포레스트 분류 | 보조 (거주가능 분류, `class_weight='balanced'`) | 정밀도, 재현율 |

- 학습 80% / 테스트 20%, 거주가능 클래스 비율 유지(stratify)
- 비거주가 98.5%라 정확도 대신 **재현율(실제 후보를 얼마나 찾았나)** 중심으로 평가

---

## 4. 분석 결과

<img width="2200" height="1238" alt="slide13_model_results" src="https://github.com/user-attachments/assets/e61ecf5e-7efd-4a8f-be67-ecea000b4558" />

| 모델 | R² | RMSE | 재현율 (보수적 / 낙관적) |
| --- | --- | --- | --- |
| 선형회귀 | 0.71 | 0.071 | - |
| **랜덤포레스트 회귀** | **0.97** | **0.024** | - |
| 랜덤포레스트 분류 | - | - | 0.75 / 0.29 |

### 주요 영향 요인 (Feature Importance)

<img width="1200" height="675" alt="feature_importance" src="https://github.com/user-attachments/assets/85395315-38ac-4dde-90f4-93bffd5faefe" />

1. **행성 반지름** 0.40
2. **빛의 양** 0.27
3. 공전주기 0.14

---

## 5. 결론

<img width="2200" height="1238" alt="slide14_conclusion" src="https://github.com/user-attachments/assets/f403b0c4-7469-457b-b27e-209871e2c12c" />

- **랜덤포레스트가 우세한 이유**: ESI는 지구 값에서 가장 높고 멀어질수록 급감하는 곡선 관계 → 직선(선형회귀)보다 구간을 나눠 판단하는 랜덤포레스트가 적합, 다중공선성에도 강함
- **활용 방안**: 새로 발견된 행성의 ESI를 예측해 점수가 높은 순으로 정밀 관측 배정
- **한계점**
  - 행성 질량 결측으로 제외, 반지름 19%는 중앙값 대체
  - ESI가 반지름·빛의 양으로 계산되는 지표라 모델이 계산식을 다시 학습한 측면 존재
  - 거주가능 후보가 55개뿐이라 분류 결과가 불안정

---

## 레포지토리 구조

```
exoplanet-habitability-prediction/
├── README.md
├── exoplanet_esi_analysis.ipynb   # 분석 코드 (Google Colab)
├── data/
│   └── phl_exoplanet_catalog_2019.csv
├── docs/
│   ├── report.pdf                 # 최종 보고서
│   └── presentation.pdf           # 발표 자료
└── images/                        # README 이미지
```

## 실행 방법

1. `exoplanet_esi_analysis.ipynb`를 [Google Colab](https://colab.research.google.com/)에서 열기
2. `phl_exoplanet_catalog_2019.csv`를 업로드 (`data/` 폴더 또는 같은 위치)
3. **런타임 → 모두 실행**

- 환경: Python, pandas, scikit-learn, matplotlib, seaborn
- 랜덤포레스트 분류 결과는 라이브러리 버전에 따라 조금 달라질 수 있음

## 참고문헌

- Schulze-Makuch, D. et al. (2011). A Two-Tiered Approach to Assessing the Habitability of Exoplanets. *Astrobiology*, 11(10).
- Basak, S. et al. (2021). Habitability Classification of Exoplanets: A Machine Learning Insight. [arXiv:1805.08810](https://arxiv.org/abs/1805.08810)
- Pratyush, P. & Gangrade, A. (2021). Automation of Transiting Exoplanet Detection, Identification and Habitability Assessment Using Machine Learning Approaches. [arXiv:2112.03298](https://arxiv.org/abs/2112.03298)
- [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/), [Our World in Data](https://ourworldindata.org/grapher/cumulative-exoplanets-by-method)

## 생성형 AI 활용

- **Claude (Anthropic)**: 주제 브레인스토밍, 데이터셋 탐색, 코드 작성 보조, 결과 해석 및 문서 작성 보조
- **Canva AI**: 발표 슬라이드 초안 디자인
- 코드 실행과 결과 검증은 Google Colab에서 직접 수행
