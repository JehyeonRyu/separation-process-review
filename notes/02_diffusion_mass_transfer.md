# 2. 확산과 상간 물질전달

> 강의: SeparationProcess2 · 교재: McCabe 17장, 21–22장 일부

## 2.1 상률과 자유도

```math
\mathcal{F} = \mathcal{C} - \mathcal{P} + 2
```

- 증류(2성분, 2상): F = 2 → P, T를 정하면 x, y가 정해진다.
- 기체 흡수: 최소 3성분(용질, 불활성 기체, 용매)이라 F = 3이다.
- 액액 추출: 최소 3성분, 2개 액상 → F = 3

## 2.2 확산의 원인

농도(활동도) 구배, 압력 구배, 온도 구배(열 확산), 외부력(강제 확산)이 확산을 일으킨다. 이 과목은 주로 **농도 구배에 의한 분자 확산**을 다룬다.

## 2.3 Fick의 법칙과 플럭스

```math
J_A = -D_{AB} \frac{dc_A}{db}
```

- $`J_A`$: 몰 평균 속도에 대한 **확산 플럭스**
- $`N_A`$: 고정 좌표에 대한 **전체 플럭스** = 확산 + 전체 흐름(bulk flow)

```math
N_A = J_A + y_A (N_A + N_B)
```

- 2성분 이상기체에서는 $`D_{AB} = D_{BA}`$이다.
- 운동량·열·물질 전달은 같은 꼴이다(유사성).

| 전달 | 식 | 확산계수 |
|---|---|---|
| 운동량 | $`\tau = -\nu\, d(\rho u)/dy`$ | 동점성계수 ν |
| 열 | $`q/A = -\alpha\, d(\rho c_p T)/dy`$ | 열확산계수 α |
| 물질 | $`J_A = -D_v\, dc_A/db`$ | 확산계수 $`D_v`$ |

## 2.4 1차원 확산의 대표 상황

**(1) 등몰 역확산 (equimolar counterdiffusion, EMCD)**: $`N_A = -N_B`$. 예: 몰잠열이 비슷한 2성분의 증류

```math
N_A = J_A = \frac{D_v}{B_T}(c_{Ai} - c_A)
```

**(2) 한 방향 확산 (unimolecular diffusion, UMD)**: $`N_B = 0`$. 예: 기체 흡수, 증발

```math
N_A = \frac{D_v \rho_M}{B_T} \ln\frac{1-y_A}{1-y_{Ai}}
= \frac{D_v \rho_M}{B_T}\,\frac{y_{Ai}-y_A}{\overline{(1-y_A)}_L}
```

- $`\overline{(1-y_A)}_L`$는 로그평균이다. UMD 플럭스는 같은 구배에서 EMCD보다 $`1/\overline{(1-y_A)}_L`$배 크다(전체 흐름이 같은 방향으로 도와주기 때문).

## 2.5 확산계수 추정

| 상 | 식 | 특징 |
|---|---|---|
| 기체 | Chapman–Enskog: $`D_{AB} = \dfrac{0.001858\,T^{3/2}\,[(M_A+M_B)/(M_AM_B)]^{1/2}}{P\,\sigma_{AB}^2\,\Omega_D}`$ | $`D \propto T^{3/2}/P`$ |
| 다공체 | Knudsen: $`D_K = 9700\, r\sqrt{T/M}`$ | 기공이 평균자유행로보다 작을 때 |
| 액체 (큰 분자) | Stokes–Einstein: $`D = \dfrac{kT}{6\pi r_0 \mu}`$ | $`D\mu/T`$ ≈ 일정 |
| 액체 (작은 분자) | Wilke–Chang 등 | 기체보다 약 10⁴배 작다 |
| 전해질 | Nernst 식 | 이온 전도도로 계산 |

- 기체 D는 약 0.1 cm²/s, 액체 D는 약 10⁻⁵ cm²/s 수준이다.
- **난류 확산**: 소용돌이(eddy)가 물질을 실어 나른다. 와확산계수가 분자 확산계수보다 훨씬 크다.

## 2.6 비정상 확산

```math
\frac{\partial c_A}{\partial t} = D_v \frac{\partial^2 c_A}{\partial b^2}
```

반무한 매체에서 표면 농도가 일정하면 해는 오차함수(erf) 꼴이다. 판(slab)이면 시간에 따른 평균 농도 변화를 급수해로 구한다.

## 2.7 무차원수

| 무차원수 | 정의 | 의미 |
|---|---|---|
| Re | $`Du\rho/\mu`$ | 관성력 / 점성력 |
| Sc | $`\mu/(\rho D_v)`$ | 운동량 확산 / 물질 확산 |
| Pr | $`c_p\mu/k`$ | 운동량 확산 / 열 확산 |
| Sh | $`k_c D / D_v`$ | 대류 물질전달 / 확산 (열의 Nu에 해당) |
| Pe | Re·Sc | 대류 / 확산 |

## 2.8 물질전달계수

```math
N_A = k_c (c_{Ai} - c_A) = k_y (y_{Ai} - y_A) = k_x (x_A - x_{Ai})
```

| 이론 | 가정 | k와 D의 관계 |
|---|---|---|
| 막 이론 (film) | 계면 근처 두께 $`B_T`$의 정체막 | $`k \propto D_v`$ |
| 침투 이론 (penetration) | 유체 덩어리가 계면에 시간 $`t_T`$ 동안 머문다 | $`k = 2\sqrt{D_v/(\pi t_T)} \propto D_v^{0.5}`$ |
| 경계층 이론 | 층류 경계층 내 확산 | $`k \propto D_v^{2/3}`$ |

실험값은 보통 $`D_v^{0.5}`$와 $`D_v^{1}`$ 사이이다.

## 2.9 이중 막 이론 (two-film theory)과 총괄계수

계면에서는 평형이라고 가정하고, 기상 막과 액상 막의 저항을 직렬로 더한다.

```math
r = k_y (y - y_i) = k_x (x_i - x) = K_y (y - y^*)
```

```math
\frac{1}{K_y} = \frac{1}{k_y} + \frac{m}{k_x}
\qquad (m: 평형선 기울기)
```

- 기체가 매우 잘 녹으면(m 작음) **기상 막 저항이 지배**한다.
- 잘 안 녹으면(m 큼) **액상 막 저항이 지배**한다.
- 실험 측정: 젖은 벽탑(wetted-wall tower)

## 2.10 물질전달 상관식

차원해석(Buckingham π)으로 $`\text{Sh} = f(\text{Re}, \text{Sc})`$ 꼴을 얻는다.

| 상황 | 상관식 |
|---|---|
| 관 내 난류 | $`\text{Sh} = 0.023\,\text{Re}^{0.8}\text{Sc}^{1/3}`$ |
| Chilton–Colburn 유사성 | $`j_M = j_H = f/2`$, $`\;j_M = \dfrac{k_y \bar M}{G}\text{Sc}^{2/3}`$ |
| 평판 층류 | $`\text{Sh} = 0.664\,\text{Re}^{1/2}\text{Sc}^{1/3}`$ |
| 구 주위 | $`\text{Sh} = 2.0 + 0.6\,\text{Re}^{1/2}\text{Sc}^{1/3}`$ (Re ≤ 1000) |

> **시험 포인트**: EMCD와 UMD 플럭스 차이(로그평균 항), 이중 막 이론에서 어느 쪽 저항이 지배하는지, 이론별 k와 D의 지수.
