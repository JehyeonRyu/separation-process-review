# 11. 팀 프로젝트: 분리탑 설계 가이드

> 강의: Team project – Column Design

## 11.1 과제 조건

- 3인 1조. 계(system), 분리 공정, 설계 변수를 팀이 자유롭게 고른다.
- 흡수·증류 외에 추출, 결정화, 흡착, 막분리도 고를 수 있다.
- 제외 주제: 암모니아–물 흡수, 벤젠–톨루엔 증류(교재 예제라서)

## 11.2 진행 순서 (강의 예시: n-헥산 / n-옥탄 증류)

1. **계와 분리 방법 선택**: 응용 분야(예: 천연가스 액 분리)와 물성(밀도, 녹는점, 끓는점 68.7 °C / 125.6 °C, 증기압)을 정리한다.
2. **방법 구현과 검증**:
   - 증기압은 Wagner 식으로 계산한다: $`\ln(P^{sat}/P_c) = (Ax + Bx^{1.5} + Cx^3 + Dx^6)/(1-x)`$, $`x = 1 - T/T_c`$
   - 이상단과 일정 몰 유량을 가정한다.
   - 직접 짠 코드를 먼저 교재 예제 21.2(벤젠–톨루엔)로 검증한다. 강의 예시에서 계산한 $`R_{Dm}`$ = 1.245는 참고값 1.213과 비슷했다.
3. **문제 설정**: 헥산 30 mol% 포화 액 원료 → 탑정 헥산 80%, 탑저 옥탄 93%, 초기 설계 $`L/D`$ = 2
4. **결과**: T-x-y 도표, McCabe–Thiele 작도, 전환류(최소 단 수), 최소 환류비($`R_{Dm}`$ = 0.2677, 참고 0.267)

## 11.3 추가로 다룰 수 있는 주제

| 주제 | 노트 |
|---|---|
| 비이상 혼합물 (예: 물–에탄올) | [1장](01_introduction_thermo.md), [8장](08_multicomponent_azeotropic.md) |
| 충전탑 운전 (HTU, NTU, 물질전달계수) | [3장](03_gas_absorption.md) |
| 압력강하, flooding/weeping (탑 직경, 판 간격) | [3장](03_gas_absorption.md), [7장](07_enthalpy_tray_efficiency.md) |
| 엔탈피 수지와 열 소요 | [7장](07_enthalpy_tray_efficiency.md) |
| 효율 (Murphree, 유효 평형 곡선) | [7장](07_enthalpy_tray_efficiency.md) |
| 다성분 (예: 펜탄–헥산–헵탄) | [8장](08_multicomponent_azeotropic.md) |
| 다른 분리 공정 (흡수, 액액 추출) | [3장](03_gas_absorption.md), [9장](09_leaching_extraction.md) |
| 최적 운전 조건 (용매, T, P, 용매량, 환류비) | [6장](06_distillation_mccabe_thiele.md) |
| 시뮬레이터 | COCO, DWSIM |

> 우리 조의 실제 프로젝트(IPA–물–시클로헥산 불균일 공비 증류)는 별도 레포 [ipa-water-cyclohexane-study](https://github.com/JehyeonRyu/ipa-water-cyclohexane-study)에 정리했다.
