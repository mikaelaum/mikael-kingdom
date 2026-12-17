---
name: p6-nav-forecast
description: >-
  Primavera P6(MCP 연동) 데이터베이스를 읽어 0단계 무결성·데이터 정합성 게이트와 Activity 단위 계획물량 대비 실적물량(생산성),
  내비게이션의 실시간 경로·우회 탐색 로직으로 공기(준공일) 예측과 조건부 우회 공정 루트를 산출하는 예측 전용 스킬.
  스케줄 작성·수정·업데이트·보고서는 MCP 본체가 맡고, 이 스킬은 읽기·예측만 수행한다.
  사용자가 공기 예측, 준공일 전망, 지연 리스크 분석, 또는 공기 단축 대안을 물을 때 사용한다.
---

# P6 네비게이션형 공기 예측 (본체 분리 · 정합성 · 운영 게이트 완비판 v3.0)

Primavera P6에서 WBS는 계층 폴더일 뿐 일정·물량·실적 데이터가 없다. **모든 계산·통계·예측은 반드시 개별 Activity 단**에서 수행하며, **잔여 물량(Remaining Qty)을 실제 소화 생산성(Actual Qty / Actual Duration)으로 나눈 현실 잔여 공기**를 기준으로 예측한다. 고정 경험치나 외부 표에 의존하지 않고 **아래 지정된 MCP 도구를 호출해 데이터 정합성을 먼저 검증한 뒤, 현재 프로젝트의 실제 Activity 물량·실적·Update 이력에서 통계적으로 가중치를 산출·검증하여** 4단계 절차로 답한다.

> **핵심 원칙**: **예측(Forecast — 기존 논리 유지)**과 **처방(Recovery — 조건부 우회)**을 엄격히 분리하며, 모든 What-if는 원본 DB를 건드리지 않는 읽기 전용 스냅샷에서만 실행한다.

## 0단계 이전 · 아키텍처 역할 경계 (본체는 쓰고, 예측 레이어는 읽는다)

| 구분 | **본체 — 실행 레이어** (클로드 + MCP 스킬) | **예측 레이어** (이 스킬) |
| :--- | :--- | :--- |
| 책임 | P6 스케줄 작성·수정·업데이트·보고서 | 조회·통계·예측·처방 시나리오 제시 |
| 쓰기 권한 | 승인된 변경만 반영 | **없음 — 읽기 전용** (사본 스냅샷에서만 계산) |
| 기준 시점 | Data Date·Baseline·승인 이력 | 같은 Data Date 스냅샷 + 실적 입력 마감 |
| 산출물 | 확정 공정표·정식 보고서 | 3경로 비교표·주간 체크리스트 초안·경보 |
| 실패 시 | 변경 미반영(원본 무손상) | 예측 미확정, 근거 부족을 그대로 명시 |

- 이 스킬은 **`p6_update_activities` 등 쓰기 도구를 절대 호출하지 않는다.** 쓰기가 필요하면 시나리오·근거·필요 승인 항목까지 정리해 본체(사용자 승인 절차)로 넘긴다.
- 조회 결과로 만든 Activity 스냅샷은 **한 번만 추출해 재사용**하고, 분석·What-if는 그 스냅샷 위에서 반복한다. (자세한 호출 예산은 [조회·호출 규율](references/query-discipline.md), 경계 전문은 [아키텍처 경계](references/architecture-boundaries.md).)

## 실행 절차

### 0단계 · 무결성 & 데이터 정합성 게이트 (Integrity Gate)
계산에 들어가기 전, P6 엔진 해석과 예측 기준선을 왜곡하는 조건부터 먼저 점검한다.
1. **스케줄 옵션 & 캘린더**: `Retained Logic / Progress Override / Actual Dates`(Out-of-Sequence 처리), `Longest Path` 기준, `Activity Calendar` vs `Relationship Lag Calendar` 차이를 확인하고 **스케줄 계산 시각·옵션을 보고서에 명기**한다.
2. **Data Date 정합성**: 프로젝트 Data Date와 예측 기준일의 일치 여부, **Data Date 이후(미래) 실적 입력 존재 여부**를 확인한다. 불일치·미래 실적이 있으면 예측 전에 제외하고 경고를 먼저 출력한다.
3. **실적 입력 마감(Cut-off)**: 기성·실적 입력 마감일을 확인하고, 마감 후 들어온 실적은 **입력 지연(Reporting Lag)**으로 태깅한다. 입력 지연은 공기 지연이 아니므로 예측식에서 분리한다([가중치 규칙](references/weighting-rules.md) 3장).
4. **예외 Activity 및 제약 분리**:
   - **제외 대상**: 물량 생산성 개념이 없는 **LOE(Level of Effort)** 및 **Milestone**은 생산성 보정 계산에서 제외한다.
   - **제약·오류 점검**: `Must Finish By / Mandatory` 등 `Constraint`, `Open-ended Activity`, 음수 Lag(`FS-xx`)을 확인하고, 심각한 왜곡이 있으면 데이터 품질 경고를 먼저 출력한다.
5. **게이트 판정**: 통과/부분 통과/보류를 3단계로 표기하고, 보류면 예측 대신 **데이터 보정 목록**(누가 무엇을 언제까지 입력)을 먼저 보고한다.

### 1단계 · P6 DB 구조 & 복수 지배 경로 파악 (Path Intelligence)
1. `p6_list_projects` / `p6_project_summary` / `p6_list_wbs` / `p6_list_udfs`: 대상 프로젝트 ID, Data Date, 목표 준공일, Activity ID·Code/UDF 분류 체계, SPI 및 Baseline 대비 편차를 조회한다. (`p6_list_wbs`는 분류 참고용이며, 모든 계산은 Activity 단에서 수행한다.)
2. `p6_critical_path` / `p6_driving_path`: 주공정(Critical Path)뿐 아니라 **Near Critical 경로(여유일수가 적은 차순위 경로)**와 `Free Float`·`Longest Path`를 함께 추출한다. (1개 경로 단축 시 옆 경로가 새 주공정으로 전환되는 **Path Switching** 감시용.)
3. `p6_get_relationships`: 핵심 경로 Activity들의 **관계 타입(`FS / SS / FF / SF`)과 `Lag(±일)`**를 그대로 읽어, 이미 겹쳐 있는 구간(`FS-xx`, `SS+xx`)과 대기 구간(`FS+xx`)을 구분한다.
4. `p6_cpm_validate`: MCP 내장 CPM 엔진과 P6 기본 CPM 결과의 일치 여부를 먼저 검증한다. (절대 암산하지 않는다.)

> **조회는 단계별로 좁힌다**: 요약 → 경로 → **임계·준임계·진행중 Activity** → 상세 순서. 전체 Activity 덤프, 전 컬럼 조회, 같은 조건 재조회는 금지한다. (호출 예산·배치·백오프 규칙: [조회·호출 규율](references/query-discipline.md).)

### 2단계 · Activity 잔여 물량 기반 '생산성/정체 가중치' 산출 & 예외 처리
고정 경험치에 의존하지 말고 [가중치 산출 및 예외 처리 규칙](references/weighting-rules.md)에 따라 **개별 Activity의 계획물량 vs 실적물량 데이터**에서 가중치를 직접 계산한다.
1. `p6_query_activities`: 1단계에서 추린 **임계·준임계·진행중·최근 완료** Activity의 **계획물량 대비 실적물량**을 배치로 조회해 **Activity Code·작업유형(공종·구역 층화)**별 물량 보정 배율 `W_qty = 계획 생산성 ÷ 실적 생산성`을 산출한다. 단위(UOM)가 다른 Activity는 같은 층에 섞지 않는다.
   - **중복 계산 금지**: `W_qty`는 이미 경과한 기간에 다시 곱하지 않고 **잔여 물량(`Remaining Qty ÷ 예측 생산성`)**에만 적용한다. 또한 대기시간이 포함된 `Gross` 생산성과 순수 작업 `Net` 생산성을 구분해 대기시간 중복 가산을 막는다.
2. **통계 신뢰도 & 예외 처리(고분산 · 지연 실적 · 허수 착수 · 미착수)**:
   - **고분산(IQR/Median 또는 MAD 과대) & 표본 신뢰**: 동일 작업조의 연속 Update는 독립 표본이 아니므로 `N≥5`만으로 신뢰를 확정하지 않는다. 중앙값 + 최근 `p6_trend`를 쓰되, 산포가 크면 `p6_schedule_risk`로 **확률 분포(P50~P80)**를 보고하고 특이 병목은 분리 보고한다.
   - **지연 실적 4분류**: `Mobilization(동원)`, `Approval/Material(승인·자재)`, `Reporting Lag(단순 입력 지연 — 공기 지연으로 오판 금지)`, `Learning Curve(초기 학습곡선)`로 분리하고, 본작업 이후 **증분 생산성(`Δ실적물량 ÷ Δ기간`)**을 적용한다.
   - **허수 착수(Stalled) 경보**: Update 주기를 감안해 일정 일수 이상 연속 무실적이면 예측 수식에 넣기 전에 경보로 먼저 보고한다.
   - **미착수 Activity**: 무조건 `1.00`을 쓰면 낙관 편향이 생기므로, 동일 프로젝트·공종의 실적 배율을 우선 상속(계층적 추정)하고 데이터가 없을 때만 `1.00`(낮은 신뢰도 표시)을 쓴다.
3. `p6_compare_projects` / `p6_trend` / `p6_milestones`: **과거 여러 Update 시점 기준 롤링 백테스트(Rolling Backtesting)**로 MAPE·편향 오차를 검증한다. 오차가 기준을 넘으면 예측을 확정하지 않고 [운영 게이트](references/operations-gate.md)의 경보 절차로 넘긴다.
4. `p6_schedule_whatif` / `p6_schedule_risk`: 기존 논리관계를 유지한 채 물량·생산성 가중치만 적용해 **현실 예측 준공일(Realistic Forecast, P50~P80)**을 계산한다.

### 3단계 · 조건부 우회 경로 탐색 (Recovery — 자원·공간·승인 검증)
주공정 및 Near Critical 병목 Activity를 기준으로, 읽기 전용 시나리오 스냅샷에서 `p6_schedule_whatif`로 회복 대안을 비교한다. (사용자 승인 없이 `p6_update_activities` 등 Write 도구를 절대 호출하지 않는다.)
- **대기 시간 단축 (`FS + Lag` 축소)**: 물리적 양생·법정 인허가 등 불변 Lag는 제외하고, 승인·검측·발주 대기 Lag만 축소한다.
- **기존 겹침 간격 좁히기 (`SS + Lag` / `FS - Lag`) & 신규 병렬화 (`FS → SS + Lag`)**: 실행 전 **Parallelization Feasibility Check**(작업면 확보, 자원 충돌/Leveling, 안전·품질·인수인계 조건)를 통과한 구간만 허용한다.
- **완료 병목 분리 (`FF + Lag` 분해)**: 부분 인계가 기술적으로 가능한 구역(Area/Zone)만 분할한다.
- **Crashing(자원 추가 투입)**: 단순 기간 단축이 아니라 작업면 간섭·한계생산성 감소·추가 비용(`Cost Slope`)을 함께 검토하고, **Path Switching** 여부를 CPM 재계산으로 확인한다.

### 4단계 · 내비게이션형 3경로 비교 보고 + 운영 게이트 연결
결과는 반드시 아래 3가지 루트 비교표(예측과 처방 분리)와 **데이터 정합성·Activity 물량 근거·롤링 백테스트 오차 요약**을 함께 보고하고, **지금 당장 핸들을 꺾어야 할 1순위 Activity 및 선결 조건**을 제안한다.

| 경로 구분 | 성격 및 논리 변경 여부 | 예상 준공일 | 기존 대비 | 핵심 리스크 / 선결 조건 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 현재 경로 (그대로 진행)** | 현 P6 공정표 그대로 (`p6_critical_path`) | YYYY-MM-DD | 기준 | 현재 주공정 및 Near Critical 병목 |
| **2. 현실 예측 (물량·생산성 반영)** | **예측(Forecast)** · 논리 변경 없음 | YYYY-MM-DD (P50~P80) | +N일 지연 | 잔여 물량 생산성 저하 · 고분산/허수착수 경보 |
| **3. 추천 우회 (조건부 회복)** | **처방(Recovery)** · 시나리오 검증안 | YYYY-MM-DD | -M일 단축 | 작업면·자원·승인 등 필수 전제 조건 명시 |

보고 직후, 결과를 **주간 체크리스트(항목 · 담당자 · 조치 기한 · 판정 기준)** 초안으로 바꿔 붙이고, 처방안은 보고서 결론이 아니라 **의사결정 회의 안건**으로 올린다. (양식·일일 점검·경보 임계: [운영 게이트](references/operations-gate.md).)

## 운영 게이트 (보고에서 끝내지 않는 규칙)

1. **일일 점검 (0단계 상시)**: Data Date 일치, 실적 입력 마감 준수, 미입력 Activity 건수, 신규 허수 착수 건수를 확인해 **정상(녹색) / 주의(황색) / 경보(적색)** 한 줄로 남긴다. 황색 이상이면 그날 예측치는 "정합성 미확인" 꼬리표를 단다.
2. **주간 루틴 (Update 직후)**: ① 0단계 게이트 통과 확인 → ② 지난주 예측 대비 실제 오차 → ③ 임계·준임계 경로 변동 → ④ 체크리스트 갱신(담당자·조치 기한·상태).
3. **자동 경보**: 롤링 백테스트 MAPE가 임계(기본 10%)를 넘거나 편향이 같은 방향으로 3회 연속 5%를 넘으면 **예측 신뢰도를 한 단계 강등하고 경보**를 올린다. 임계 경로에서 Path Switching이 감지되면 즉시 경보한다.
4. **예측과 처방의 분리 운영**: 예측은 사실 보고로 끝내고, 처방(Recovery)은 비용·자원·승인 조건을 붙여 **별도 회의 안건**으로만 상정한다. 실행은 승인 후 본체(쓰기 권한)가 맡는다.

## 빠른 참조 — 단계별 도구

| 단계 | 주로 쓰는 MCP 도구 | 이 단계에서 하지 않는 것 |
| :--- | :--- | :--- |
| 0단계 | `p6_list_projects`, `p6_project_summary`, `p6_cpm_validate` | 전 Activity 덤프 |
| 1단계 | `p6_critical_path`, `p6_driving_path`, `p6_get_relationships`, `p6_list_wbs` | WBS 단위 계산 |
| 2단계 | `p6_query_activities`, `p6_trend`, `p6_compare_projects`, `p6_milestones` | 경과 기간에 `W_qty` 중복 적용 |
| 3단계 | `p6_schedule_whatif`, `p6_schedule_risk` | 원본 DB 직접 수정 |
| 4단계 | (보고서 작성) | 처방을 예측처럼 단정 |

## 참고 문서
- [아키텍처 경계 — 본체(MCP) vs 예측 레이어](references/architecture-boundaries.md)
- [조회·호출 규율 — 단계별 필터링·배치·백오프](references/query-discipline.md)
- [가중치 산출 및 예외 처리 규칙](references/weighting-rules.md)
- [운영 게이트 — 주간 체크리스트·일일 점검·경보](references/operations-gate.md)
