# 분리공정 복습 노트 (Separation Process Review)

화공생명공학과 분리공정 강의를 장별로 다시 정리한 복습용 노트다. 핵심 개념, 주요 식, 그래프 읽는 법, 계산 순서, 시험 포인트를 담았다.

- 주교재: McCabe, Smith & Harriott, *Unit Operations of Chemical Engineering*, 7th ed.
- 참고: Seader, Henley & Roper, *Separation Process Principles*
- 강의 자료 원본(PDF)은 교수님 자료라서 올리지 않았다. 여기 있는 건 직접 정리한 노트뿐이다.
- 수식은 GitHub의 LaTeX 렌더링(`$...$`)으로 표시된다.

## 목차

| # | 주제 | 핵심 키워드 |
|---|---|---|
| 1 | [분리공정 개요와 상평형 열역학](notes/01_introduction_thermo.md) | ESA/MSA, 분리 순서 규칙, 퓨가시티, K값, α, γ 모델 |
| 2 | [확산과 상간 물질전달](notes/02_diffusion_mass_transfer.md) | Fick, EMCD/UMD, 확산계수, 막·침투 이론, 이중 막 이론, Sh 상관식 |
| 3 | [기체 흡수](notes/03_gas_absorption.md) | 충전탑, loading/flooding, 조작선, $`(L/V)_{min}`$, HTU·NTU |
| 4 | [가습과 냉각탑](notes/04_humidification.md) | 습도, 습구 온도, Lewis 관계, 냉각탑 엔탈피 추진력 |
| 5 | [평형 단 조작](notes/05_equilibrium_stages.md) | 이상단, 병류/십자류/향류, 조작선, Kremser 식 |
| 6 | [증류: 플래시와 McCabe–Thiele](notes/06_distillation_mccabe_thiele.md) | q선, 조작선, Fenske, 최소·최적 환류비 |
| 7 | [엔탈피 수지·체판탑·효율·회분 증류](notes/07_enthalpy_tray_efficiency.md) | 엔탈피–조성 도표, weeping/flooding, Murphree, Rayleigh |
| 8 | [다성분 증류, 공비·추출 증류](notes/08_multicomponent_azeotropic.md) | 기포점/이슬점, LK/HK, Fenske–Underwood–Gilliland, 공비 |
| 9 | [침출과 액액 추출, 초임계 추출](notes/09_leaching_extraction.md) | 향류 침출, 삼각 도표, 지렛대 규칙, 추출 인자, SCF |
| 10 | [결정화](notes/10_crystallization.md) | 과포화, 준안정 영역, 핵생성, 결정 성장, MSMPR |
| 11 | [팀 프로젝트: 분리탑 설계 가이드](notes/11_column_design_project.md) | 설계 순서, 검증, 추가 주제 |
| 12 | [팀 프로젝트: IPA–물–시클로헥산 발표 노트](project-ipa-water-cyclohexane/README.md) | 불균일 공비 증류, DWSIM, 순도·회수율, 질의응답 |

## 한눈에 보는 요약

### 모든 분리의 공통 구조

1. **평형**이 분리의 한계를 정한다. K, α, $`K_D`$, 용해도가 여기에 해당한다.
2. **물질전달**이 속도를 정한다. k, $`K_y a`$, HTU가 여기에 해당한다.
3. **물질수지**가 조작선을 만든다.
4. 평형선과 조작선 사이를 **계단(이상단)** 또는 **적분(NTU)** 으로 세면 장치 크기가 나온다.
5. 실제 장치는 **효율**과 **유체역학 한계**(flooding, weeping)로 보정한다.

### 단 수 계산법 고르기

| 상황 | 방법 |
|---|---|
| 이성분, 평형선이 곡선 | McCabe–Thiele 작도 |
| 평형선·조작선이 둘 다 직선 (희박 흡수·탈거·추출, 일정 underflow 침출) | Kremser 식 |
| 충전탑 | $`Z = H_{Oy} N_{Oy}`$ |
| 다성분, 빠른 추정 | Fenske → Underwood → Gilliland (FUG) |
| 다성분, 정밀 계산 | 단별 계산 (Lewis–Matheson) 또는 시뮬레이터 |
| L, V가 크게 변함 | 엔탈피 수지 반영, 또는 용질이 없는 기준 유량 |

### 꼭 외울 식

| 식 | 쓰임 |
|---|---|
| $`K_i = y_i/x_i = \gamma_i P_i^s/P`$ | 기액 평형 |
| $`y = \dfrac{\alpha x}{1+(\alpha-1)x}`$ | 상대휘발도가 일정할 때 평형 곡선 |
| $`\dfrac{1}{K_y} = \dfrac{1}{k_y} + \dfrac{m}{k_x}`$ | 이중 막 저항 |
| $`Z_T = H_{Oy} N_{Oy}`$ | 충전탑 높이 |
| $`N = \dfrac{\ln[(y_b-y_b^*)/(y_a-y_a^*)]}{\ln A}`$, $`A = \dfrac{L}{mV}`$ | Kremser 식 |
| $`y = \dfrac{R_D}{R_D+1}x + \dfrac{x_D}{R_D+1}`$ | 정류부 조작선 |
| $`y = -\dfrac{q}{1-q}x + \dfrac{x_F}{1-q}`$ | 원료선 |
| $`N_{min}+1 = \dfrac{\ln[(x_D/(1-x_D))((1-x_B)/x_B)]}{\ln\alpha}`$ | Fenske 식 |
| $`\sum \dfrac{\alpha_i x_{Fi}}{\alpha_i-\theta} = 1-q`$ | Underwood 식 |
| $`\eta_M = \dfrac{y_n - y_{n+1}}{y_n^* - y_{n+1}}`$ | Murphree 효율 |
| $`\ln\dfrac{n_0}{n_1} = \displaystyle\int_{x_1}^{x_0}\dfrac{dx}{y-x}`$ | Rayleigh 식 (회분 증류) |
| $`n = n^\circ e^{-L/G\tau}`$, $`B^\circ = Gn^\circ`$ | MSMPR 결정기 |

### 자주 헷갈리는 것

- 흡수 조작선은 평형선 **위**, 탈거 조작선은 평형선 **아래**에 있다.
- q = 1이면 원료선이 수직, q = 0이면 수평이다. 과냉 액체는 q > 1이다.
- 재비기와 부분 응축기는 각각 이상단 **1개**로 센다.
- 최소 환류비에서는 단 수가 **무한대**, 전환류에서는 단 수가 **최소**다.
- 비이상계의 $`R_{Dm}`$은 원료선 교점이 아니라 평형 곡선의 **접선**으로 구할 때가 있다.
- 같은 용매량이면 **향류**가 병류·십자류보다 분리가 잘 된다.
- 공기–물 계에서는 습구 온도 ≈ 단열 포화 온도다(Lewis 관계). 다른 계에서는 다르다.
- 습도 $`\mathcal{H}`$는 건조 기체 기준 질량비다. 상대습도와 다르다.

## 팀 프로젝트: IPA–물–시클로헥산 불균일 공비 증류

- [발표 학습노트](project-ipa-water-cyclohexane/README.md): PPT v4 1–12페이지 해설, 질의응답 대비, 꼭 기억할 수치
- [6페이지 발표 대본](project-ipa-water-cyclohexane/script-page6.md)
