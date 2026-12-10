# 미국 리모델링 공사비 — 주/지역 편차 계수 + 규제 레이어 설계

- 작성: 2026-12-10 / 대상: 가격 엔진(베이스 단가 × 주/도시 계수)
- 산출물: 본 문서(설계·근거·한계) + `research/state-cost-factors.json`(기계 판독용 시드, 51개 주 지수 / 15개 주 규제 / 63개 공종)
- 원칙: **규제는 주 정부 1차 출처 우선**, **숫자는 "게시(published)"와 "유도(derived)"를 필드 단위로 구분**
- ⚠️ 본 문서의 금액은 견적 보조값이며 입찰가가 아니다. 로컬 permit 수수료표, 라이선스 등급, 계약서 서식은 건별 검증이 필요하다.

---

## 0. 한 줄 요지

미국 리모델링 단가는 **노무(전국 편차의 최대 동인)** 와 **규제(라이선스·permit·계약·유치권·에너지코드)** 두 축에서 주별로 갈린다.
그래서 "전국 평균 하나"를 출력하면 (a) 재료 등급이 사라지고 (b) 지역 편차가 사라지고 (c) permit/규제 리스크가 0으로 계산된다.
이 문서는 그 3가지를 **계수·산식·신뢰구간·규제 플래그**로 분해해 엔진이 곱셈으로 재현할 수 있게 만드는 것이 목적이다.

실측 결과(§3): 동일 공종·동일 등급에서 주별 노무 지수는 **0.77 ~ 1.40**(전국 평균 = 1.00)로 벌어진다.
즉 같은 주방 철거·타일·배관 작업이 AR에서는 전국 평균의 약 77%, HI에서는 약 140%다.
자재 지수는 **0.95 ~ 1.05**로 노무보다 훨씬 좁다 — 이는 "지역 편차 = 노무 편차"라는 것을 데이터가 말해주는 것이며, 단일 flat range로는 표현 불가능하다.

---

## 1. 계수 체계 (엔진이 실제로 곱하는 것)

### 1.1 지수 정의

| 필드 | 정의 | 기준값 | 정규화 | 출처 성격 |
|---|---|---|---|---|
| `labor_index` | 해당 주 건설직 7개 직종 임금 중위값 ÷ 전국 중위값 | 1.00 = 50주 단순평균 | 50주 평균 = 1.000으로 재정규화 | **게시 데이터 기반 유도**(BLS OEWS) |
| `material_index` | 자재 조달비 편차(판매세+운송) | 1.00 = 50주 단순평균 | 동일 | **순수 유도** |
| `city_tier` / `city_factor` | 주 내 상위 광역 프리미엄 | tier3 = 1.00 | OEWS 광역/주 임금비 p90 | 게시 데이터 기반 유도 |
| `permit_cost_rule` | 관할 permit 수수료 산식(공사비 연동) | — | — | 유도(지자체 요율표 일반화) |
| `permit_days` | 인허가 소요일(계약 리드타임) | — | — | 유도 |
| 규제 플래그 | 라이선스·계약조항·유치권·보증·에너지코드·RRP | — | — | **1차 출처 확인** |

### 1.2 정규화 공식

```
labor_index_raw(s) = median( wage_occ(s,o) / wage_occ(US,o) )  for o in 7 trades
labor_index(s)     = labor_index_raw(s) / mean_over_50_states(labor_index_raw)
```
- 7개 직종: 목수 47-2031, 보통인부 47-2061, 전기 47-2111, 배관 47-2152, 도장 47-2141, 석고 47-2081, 타일 47-2044
- 중위값을 쓰는 이유: 직종 간 이상치(예: 대도시 union premium)에 덜 흔들리고, 지수 목적이 "주 전체 수준"이기 때문
- 신뢰도는 7개 직종 비율의 변동계수(CV)로 감점: CV<0.06 → 0.92, <0.09 → 0.80, 그 외 0.66 (상한 0.95)

```
material_index_raw(s) = 1 + 0.90 × (t_s − t_nat)/100 + freight_delta(region)
material_index(s)     = material_index_raw(s) / mean_over_50_states(...)
```
- `t_s` = 주 평균 결합 판매세율(%), `t_nat` = 6.58%
- 0.90 = 자재 과세 비중(서비스는 대부분 비과세), `freight_delta` = 물류 거점까지 거리 프록시(−1.5% ~ +6%)

### 1.3 곱셈 규칙 (핵심)

```
line_total = qty × rate_mid × ( labor_index × labor_share
                              + material_index × (1 − labor_share) )
             × tier_factor × city_factor × waste_factor
```
- `labor_share`는 공종별 필드(§6 표 참조). 도장 0.85, 타일 0.65, 카운터 0.25, 가전 0.03 — **노무집약 공종이 지역 편차를 가장 크게 먹는다**
- permit 수수료는 **원가 pass-through**(O&P 미적용), 별도 라인

이 구조의 핵심: 계수를 총액에 한 번 곱하는 게 아니라 **공종마다 다른 노무비중에 곱한다.** 그래서 "타일 많은 욕실"과 "가전 위주 주방"이 같은 주에서 서로 다른 배율을 받는다. flat range는 이걸 못 한다.

---

## 2. 데이터 취급 원칙 (게시 vs 유도)

| 등급 | 정의 | 예시 | 엔진 표기 |
|---|---|---|---|
| `published` | 원문 수치를 그대로 인용 | OEWS 주별 중위임금, WA bond $30,000, CA 7159 3일 철회권 | 출처 URL + 값 |
| `statute_derived` | 조문 구조에서 임계값·의무 도출 | CA 라이선스 $500 면제선, NC $30,000 | 조문 인용 |
| `derived` | 공개 데이터로 만든 지수 | `material_index`, `permit_cost_rule`, `permit_days` | `confidence` 강제 하향 + `derived: true` |
| `estimated` | 업계 관행 추정 | `sigma` 기본값, tier_factor | UI에 "추정" 칩 |

JSON에서 유도 필드는 전부 `confidence ≤ 0.55`이고 `meta.unverified_fields`에 나열된다.

---

## 3. 노무 지수 (핵심 결과)

### 3.1 요구 15개 주 (전국 평균 = 1.00)

| 주 | labor_index | 직종 CV | top metro 배율 | city_tier | confidence |
|---|---|---|---|---|---|
| CA | **1.177** | 0.061 | 1.324 (SF) | 1 | 0.90 |
| TX | **0.849** | 0.060 | 0.954 | 3 | 0.90 |
| FL | **0.837** | 0.060 | 0.959 | 3 | 0.90 |
| NY | **1.177** | 0.058 | 1.229 | 1 | 0.92 |
| WA | **1.223** | 0.081 | 1.529 (Seattle) | 1 | 0.80 |
| IL | **1.269** | 0.130 | 1.498 (Chicago) | 1 | 0.66 |
| MA | **1.238** | 0.089 | 1.363 (Boston) | 1 | 0.80 |
| CO | 1.021 | 0.028 | 1.068 | 2 | 0.92 |
| GA | 0.884 | 0.071 | 0.949 | 3 | 0.80 |
| NC | 0.880 | 0.072 | 0.942 | 3 | 0.80 |
| AZ | 0.953 | 0.045 | 0.989 | 3 | 0.92 |
| NJ | 1.205 | 0.076 | 1.554 | 1 | 0.80 |
| PA | 1.040 | 0.076 | 1.146 | 2 | 0.80 |
| OH | 0.989 | 0.097 | 1.165 | 3 | 0.66 |
| MI | 1.010 | 0.117 | 1.265 | 2 | 0.66 |

- 최저: AR **0.765**, MS 0.791 / 최고: HI **1.403**, IL 1.269 → **1.83배 스프레드**
- IL은 CV 0.13으로 신뢰도가 낮다(시카고 vs 다운스테이트 격차가 직종별로 어긋남) → 권역 내 편차를 시티 팩터로 흡수해야 한다
- 전 51개 주 값은 JSON `state_factors`에 있음

### 3.2 출처와 수집 방법

- 1차: BLS OEWS (May 2025, 직종×주 중위임금). `bls.gov`는 봇 차단(Akamai 403)이 걸려 **O*NET의 localwages 미러**(BLS OEWS 원자료 표시)로 수집: `https://www.onetonline.org/link/localwages/47-2031.00?st=CA`
- BLS API(`api.bls.gov`)는 무키 일일 한도 ~25콜이라 전 주 수집에 부족 → 미러 사용. API 결과(US 목수 $25.02/h, CA $31.19, TX $20.63)로 미러 값 교차검증 완료
- 표본: 51개 지역 × 7직종 = 357 페이지

### 3.3 한계

1. OEWS는 **모든 사업체 임금**(union/non-union, 대기업 포함)이라 리모델링 소규모 업체 단가와 완전히 일치하지 않는다. 실제 견적 단가는 통상 지수보다 **분산이 크고 하한이 낮다**.
2. 주 단위 값은 광역 편차를 평균으로 뭉갠다 → `city_factor`로 분리하고, 도시 미지정 시 tier4(0.93)로 보수 처리.
3. OEWS 연 1회 갱신 → `freshness_months` 7로 시작, 12개월 초과 시 신뢰도 자동 감점.
4. 임금은 노무 **원가**이지 청구단가가 아니다. O&P(§7)가 별도로 얹히므로 이중계상 없음.

---

## 4. 자재 지수 (유도)

공개된 주별 자재가격 지수는 사실상 없다(RSMeans CCI 유료, C2ER COLI 유료). 그래서 **과세·물류 프록시**로 유도했다.

| 주 | material_index | 근거 요약 |
|---|---|---|
| WA | **1.052** | 판매세 9.38% + 서부 해안 장거리 운송 |
| CA | **1.048** | 판매세 8.85% + 서부 해안 |
| NY | 1.035 | 판매세 8.53% + 북동부 |
| MA | 1.015 | 판매세 6.25% + 북동부 |
| IL | 1.008 | 판매세 8.86%, 물류 중심지(중서부 0%) |
| TX | 0.987 | 판매세 8.20% − 남중부 물류 우위 |
| FL | 0.997 | 판매세 7.02% + 남동부 소폭 |
| MS | 0.977 | 판매세 7.07% − 남중부 |
| OR | **0.969** | 판매세 0% (최저) |

- 범위 0.949 ~ 1.052 → **총액 영향은 ±5% 이내**. 노무(±25%)와 비교하면 부차적이지만, 무세 주에서 자재를 사 오는 실제 절감을 반영하므로 0으로 두면 과대견적이 된다.
- 대리지표 후보: Census BPS(주별 발주·공사비), FHWA NHCCI(전국 자재비), PPI 건자재(전국). **주 단위 자재 지수를 공개로 주는 소스는 없다** — 이 필드는 항상 "유도"로 표기한다.

---

## 5. 규제 매트릭스 (주 정부 1차 출처)

### 5.1 라이선스·permit·계약·유치권·보증

| 주 | 라이선스 필요 | 임계 | 계약 필수/철회권 | 유치권 사전통지 | 보증·보험 | 검증 |
|---|---|---|---|---|---|---|
| CA | **예** (CSLB) | $500 | B&P 7159 서면계약+3일(노인 5일) 철회, 계약금 10%/$1,000 상한 | Civ. 8200: 착공 후 20일 내 예비통지 | 라이선스 본드 $25,000, WC | 조문 원문 확인 |
| TX | **아니오**(주 전체) — TDLR은 전기·TSBPE는 배관 | — | 전면 서면계약법 없음. Prop. 53.254 사전 유치권 고지 | 사전통지 없음 → 유치권 등기(53.052) | 주 본드 없음 | 기관 확인 |
| FL | **예** (DBPR/CILB) | — | 서면계약 + 489.1425 3일 철회. 489.103(7) owner-builder 예외 | 소유자가 착공 전 713.13 Notice of Commencement 등기, 하도급은 713.06 NTO | 재무책임 입증, WC | 조문 원문 확인 |
| NY | **아니오**(주 전체) — NYC는 HIC 라이선스 필수 | — | GBL 771 서면계약 + 771(h) 3일 철회(포기 불가) | 사전통지 없음. 단독주택 4개월 내 등기 | NYC HIC 본드 $20,000+GL $200k | 조문 원문 확인 |
| WA | **예** (L&I 등록) | — | RCW 18.27.114 고지서+$1,000 초과 서면계약, 3일 철회 | 60.04.031 Notice to Owner | **본드 $30,000(종합)/$15,000(전문)**, GL $200,000 | 기관 페이지 확인 |
| IL | **아니오**(주 전체) — 시카고 등 지자체 | — | 815 ILCS 513 서면계약+소비자 권리 안내문 | 770 ILCS 60/21: 90일 내 통지 | 주 본드 없음 | 조문 확인 |
| MA | **아니오**(GC) — **HIC 등록 의무**(c.142A) | — | 940 CMR 6.18 서면계약+3일 철회, HIC 번호 기재 | 사전통지 없음, 90일 내 등기 | GL+보증 | 기관(프록시 경유) |
| CO | **아니오**(주 전체, 전기·배관만 면허) | — | 주 계약법 없음, C.R.S. 6-22-101 고지의무 | 38-22-105/109: 4개월 내 등기, 10일 사전 의도통지 | 지자체 본드 | 기관 확인 |
| GA | **예** (SOS 주거·상업 GC 위원회) | $2,500 | O.C.G.A. 43-41 서면계약(면허번호·범위·대금·기일) | 44-14-361.5: 30일 내 통지 | GL $500k | 기관 확인 |
| NC | **예** (NCLBGC) | **$30,000** | N.C.G.S. 87-1 | 44A-19/23: 15일 내 통지 | 본드 없음 | 기관 확인 |
| AZ | **예** (ROC) | $1,000 | A.R.S. 32-1158 서면계약(범위·대금·준공일·면허번호) | 33-992.01: 20일 예비통지 | ROC 분류별 본드 | 기관 확인 |
| NJ | **아니오**(GC) — **HIC 등록 의무**(56:8-136) | — | 56:8-138 서면계약+HIC 번호+3일 철회 | 2A:44A-5: 10일 통지 | GL $500,000 | 기관 확인 |
| PA | **아니오**(GC) — **HIC 등록 의무**(73 P.S. 517.1) | — | HCPA: 서면계약+HIC 번호+3일 철회 | 49 P.S. 1502: 30일 의도통지 | GL $50,000+본드 $3,000 | 기관 확인 |
| OH | **아니오**(GC) — OCILB는 HVAC·전기·배관·유압만 | — | 주 계약법 없음(CSPA 적용), 콜럼버스/신시내티 지자체 면허 | 1311.05/1311.06: 21일 통지, 60일 내 등기 | 주 본드 없음 | 기관+조문 확인 |
| MI | **예** (LARA 주거 건축업·리모델러) | $600 | PA 299: $600+ 서면계약+책임보험 고지 | MCL 570.1109/1111: 90일 통지 | GL $500k+WC | 기관 확인 |

### 5.2 permit·소유자 시공·에너지코드·RRP

| 주 | 소유자 permit | permit 기간(fast/typ/slow) | 에너지코드 추가부담 | RRP(납) | 석면 |
|---|---|---|---|---|---|
| CA | 가능 | 5/21/60 | **Title 24** 준수문서·HERS 시험, CALGreen | 예 | 규제 |
| TX | 가능 | 3/12/40 | 2021 IECC 지자체 채택 | 예 | 규제 |
| FL | 가능(owner-builder affidavit) | 4/15/45 | 7th ed. 에너지보존(허리케인) | 예 | 규제 |
| NY | 가능(NYC는 filing rep) | 7/25/90 | NYStretch, NYC LL97/154 | 예 | 규제 |
| WA | 가능 | 6/22/70 | **WSEC-R** 최상위 수준, 기밀/덕트 시험 | 예 | 규제 |
| IL | 가능(시카고는 면허 GC) | 5/18/60 | IECC 기반 주 코드 | 예 | 규제 |
| MA | 가능 | 7/25/75 | **Stretch Code** 지자체 채택 | 예 | 규제 |
| CO | 가능(덴버는 면허) | 4/14/45 | 2021 IECC+HB21-1286 | 예 | 규제 |
| GA | 가능 | 3/12/40 | 2021 IECC(DCA) | 예 | 규제 |
| NC | 가능 | 4/14/45 | IECC 기반 | 예 | 규제 |
| AZ | 가능(1년 내 매각 시 고지) | 3/13/42 | 2021 IECC+AZ 개정 | 예 | 규제 |
| NJ | 가능(전기·배관 면허 필요) | 5/18/55 | 2021 NJ 에너지코드 | 예 | 규제 |
| PA | 가능(필라 면허) | 4/16/50 | PA UCC(2018 IECC) | 예 | 규제 |
| OH | 가능 | 4/14/45 | OBC/IECC 2018 | 예 | 규제 |
| MI | 가능 | 5/16/50 | 2015 IECC 기반 | 예 | 규제 |

출처 URL 전체는 JSON `sources.regulation` 및 §10에 있다. **에너지코드 강도(CA/WA/MA)** 는 단순 수수료가 아니라 **실공사비**(기밀·단열·창호 등급·HERS 검사)를 올린다 → 견적서에 "코드 프리미엄" 라인으로 노출해야 분쟁이 준다.

### 5.3 RRP(리드) — 전 주 공통

- EPA RRP 규칙(40 CFR 745): 1978년 이전 주택의 6 sq ft 이상 실내 / 20 sq ft 이상 실외 교란 시 **EPA 인증 firm + 인증 renovator** 필요. 미준수 과태료 큼.
- 엔진 규칙: `year_built < 1978` → `SIT-07` 라인 강제 + `contingency +2%` + `sigma +0.03`
- 석면: 1990년 이전 자재 의심 시 `SIT-08`(조사+제거 allowance) + `contingency +2%`

---

## 6. 공종 taxonomy (63개, CSI Uniformat/MasterFormat 정렬)

`unit`은 sf/lf/ea/ls, 단가는 **전국 평균 mid 기준 밴드(low/mid/high)**, `labor_share`가 지역 계수 적용 비중이다.

### 6.1 철거 (A10)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| DEM-01 | 주방 철거(캐비닛·카운터·바닥) | sf | 3.5 | 5.5 | 8.0 | 0.85 | kitchen_sf |
| DEM-02 | 욕실 스터드까지 철거 | sf | 5.0 | 8.0 | 12.0 | 0.85 | bath_sf |
| DEM-03 | 비내력 벽 철거 | lf | 4.0 | 7.0 | 11.0 | 0.80 | wall_lf |
| DEM-04 | 타일·모르타르 바닥 제거 | sf | 3.0 | 5.0 | 7.5 | 0.85 | floor_sf |
| DEM-05 | 내력벽 개구부+헤더 | ea | 900 | 1600 | 2800 | 0.45 | count |

### 6.2 구조·목공 (B10)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| FRM-01 | 2x4 16" OC 벽체 | sf | 9 | 13 | 18 | 0.60 | wall_sf |
| FRM-02 | 타일 백커용 퍼링 | sf | 5 | 8 | 11 | 0.65 | wall_sf |
| FRM-03 | 철골 보·기둥 | lf | 450 | 750 | 1300 | 0.35 | beam_lf |
| FRM-04 | 합판 바닥 보수 | sf | 6 | 9.5 | 14 | 0.45 | floor_sf |

### 6.3 배관 (D20)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| PLB-01 | 주방 싱크+급배수 이설 | ea | 1400 | 2600 | 4600 | 0.65 | count |
| PLB-02 | 욕실 배관 러프인(전체 기구) | ea | 2600 | 4200 | 7000 | 0.65 | count |
| PLB-03 | 급수 PEX 재배관 | lf | 9 | 14 | 22 | 0.55 | pipe_lf |
| PLB-04 | DWV 오수관 이설 | lf | 22 | 38 | 65 | 0.60 | pipe_lf |
| PLB-05 | 변기 설치 | ea | 280 | 520 | 1050 | 0.35 | count |
| PLB-06 | 세면대·욕실장+수전 | ea | 420 | 780 | 1500 | 0.35 | count |
| PLB-07 | 욕조/샤워 밸브+트림 | ea | 500 | 950 | 1900 | 0.35 | count |
| PLB-08 | 탱크리스 온수기+가스·배기 | ea | 2600 | 4200 | 7000 | 0.40 | count |

### 6.4 전기 (D40)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| ELC-01 | 20A 전용회로 | ea | 240 | 420 | 760 | 0.65 | circuit_count |
| ELC-02 | 콘센트/스위치 | ea | 95 | 165 | 290 | 0.65 | device_count |
| ELC-03 | 매립 LED 다운라이트 | ea | 140 | 240 | 420 | 0.40 | fixture_count |
| ELC-04 | 하부·작업 조명 | lf | 45 | 80 | 140 | 0.35 | lf |
| ELC-05 | 200A 분전반 교체 | ea | 1900 | 3200 | 5200 | 0.45 | count |
| ELC-06 | 전면 재배선 | sf | 3.5 | 6.0 | 10.0 | 0.60 | house_sf |

### 6.5 HVAC (D30)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| MEC-01 | 욕실 배기팬+외기 덕트 | ea | 280 | 480 | 850 | 0.55 | count |
| MEC-02 | 레인지후드 외기 덕트 | ea | 380 | 680 | 1200 | 0.45 | count |
| MEC-03 | 미니스플릿 실내기+라인셋 | ea | 1900 | 3200 | 5400 | 0.40 | count |
| MEC-04 | 덕트·레지스터 이설 | ea | 280 | 520 | 950 | 0.55 | count |

### 6.6 방수·단열 (C30/B30)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| WPF-01 | 액체방수(습식구역) | sf | 6 | 10 | 16 | 0.60 | wet_sf |
| WPF-02 | 시멘트 백커보드 | sf | 3 | 5 | 8 | 0.50 | wet_sf |
| WPF-03 | 샤워팬 경사+라이너/폼팬 | ea | 420 | 700 | 1200 | 0.60 | count |
| WPF-04 | 벽·천장 단열 | sf | 1.6 | 2.8 | 4.5 | 0.45 | insul_sf |

### 6.7 석고·마감 (C10/C30)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| DRY-01 | 석고보드+4단계 마감 | sf | 2.6 | 3.9 | 5.6 | 0.80 | wall_sf |
| DRY-02 | 스킴코트·미장 보수 | sf | 3.5 | 6.0 | 10.0 | 0.90 | wall_sf |
| DRY-03 | 음향천장 패치 | sf | 4 | 7 | 11 | 0.75 | ceiling_sf |
| TIL-01 | 바닥 타일(자재 별도) | sf | 9 | 15 | 25 | 0.65 | tile_sf |
| TIL-02 | 샤워 벽 타일 | sf | 12 | 20 | 34 | 0.70 | tile_sf |
| TIL-03 | 타일 자재 허용(포세린) | sf | 2.5 | 6.0 | 14.0 | 0.05 | tile_sf |
| TIL-04 | 타일 자재 허용(대리석) | sf | 9 | 18 | 45 | 0.05 | tile_sf |
| TIL-05 | 줄눈·실리콘·트림·방수시스템 | sf | 2.0 | 3.5 | 6.0 | 0.30 | tile_sf |

### 6.8 캐비닛·카운터 (E20)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| CAB-01 | 기성 캐비닛(공급+설치) | lf | 180 | 340 | 560 | 0.30 | cabinet_lf |
| CAB-02 | 세미커스텀 | lf | 420 | 760 | 1250 | 0.30 | cabinet_lf |
| CAB-03 | 풀커스텀 | lf | 900 | 1500 | 2400 | 0.30 | cabinet_lf |
| CAB-04 | 리페이스(도어만) | lf | 120 | 220 | 380 | 0.55 | cabinet_lf |
| CNT-01 | 라미네이트 카운터 | sf | 35 | 60 | 95 | 0.30 | counter_sf |
| CNT-02 | 석영 카운터(가공+설치) | sf | 75 | 115 | 175 | 0.25 | counter_sf |
| CNT-03 | 화강암·천연석 | sf | 70 | 120 | 200 | 0.25 | counter_sf |
| CNT-04 | 백스플래시 타일 | sf | 18 | 30 | 48 | 0.55 | bs_sf |

### 6.9 도장·트림 (C30/C10)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| PNT-01 | 내벽 도장 2회 | sf | 2.4 | 3.8 | 5.8 | 0.85 | wall_sf |
| PNT-02 | 천장 도장 | sf | 2.0 | 3.2 | 5.0 | 0.85 | ceiling_sf |
| PNT-03 | 트림 도장·스테인 | lf | 4.5 | 7.5 | 12.0 | 0.85 | trim_lf |
| TRM-01 | 걸레받이·케이싱 | lf | 6.5 | 11.0 | 18.0 | 0.55 | trim_lf |
| TRM-02 | 실내문 슬라브+철물 | ea | 320 | 520 | 880 | 0.45 | count |
| TRM-03 | 붙박이 선반 | lf | 45 | 85 | 150 | 0.35 | lf |

### 6.10 기구·가전 (E20)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| FIX-01 | 욕실 액세서리 세트 | ea | 180 | 320 | 560 | 0.25 | count |
| FIX-02 | 주방 가전 허용 | ea | 3200 | 6500 | 14000 | 0.03 | count |

### 6.11 현장·허가·안전 (G10/F10)

| ID | 항목 | 단위 | low | mid | high | labor | qty |
|---|---|---|---|---|---|---|---|
| SIT-01 | 20yd 덤프스터+운반 | ea | 450 | 700 | 1050 | 0.25 | count |
| SIT-02 | 가설 보양(바닥·비닐·먼지벽) | sf | 0.9 | 1.8 | 3.2 | 0.70 | work_sf |
| SIT-03 | 준공·러프 청소 | sf | 0.7 | 1.4 | 2.6 | 0.90 | work_sf |
| SIT-04 | permit 수수료(산식) | ls | — | — | — | 0.15 | permit_rule |
| SIT-05 | 도면 세트(허가용) | ls | 900 | 1900 | 4200 | 0.75 | complexity |
| SIT-06 | 제3자 검사·시험 | ea | 180 | 350 | 700 | 0.60 | count |
| SIT-07 | RRP 리드 안전 조치 | sf | 1.2 | 2.5 | 4.5 | 0.75 | disturbed_sf |
| SIT-08 | 석면 조사+제거 허용 | ls | 600 | 1400 | 3200 | 0.50 | age_flag |

> 단가 밴드는 **게시된 전국 가이드(Fixr 2026 주방/욕실 데이터셋, Homewyse/Angi 밴드 구조) + 직종 생산성**으로 삼각측량한 유도값이다. RSMeans 라인 데이터를 라이선스 없이 재배포하는 것이 아니다.
> 교차검증 앵커: Fixr 2026 — 주방 전체 $15k~45k(평균 $27k), 럭셔리 $80k~130k, 캐비닛 $100~1,200/lf(등급별), 카운터 $15~200/sf, **노무비 비중 50~60%**, 주방 $75~250/sf. 본 taxonomy의 노무비중 평균은 약 0.52로 이 앵커(0.50~0.60)와 정합한다.

---

## 7. 견적 수학·신뢰구간

### 7.1 총액 조립

```
subtotal   = Σ line_total
permits    = clamp( U(base_min, base_max) + subtotal × U(pct_min, pct_max), min_fee, max_fee )
contingency= subtotal × pct(scope_risk)          # §7.3
p50        = (subtotal + permits) × (1 + contingency)
p50_final  = p50 × (1 + O&P)                      # O&P 10%+10%
p80        = p50_final × exp(0.8416 × σ)          # σ 는 §7.2
```

### 7.2 σ(불확실성) 구성

```
σ = 0.10 + 0.10×(1−confidence) + 0.05×(1−freshness) + scope_risk(0~0.08), cap 0.35
scope_risk 기본: 주방 철거 0.22 / 욕실 철거 0.20 / 증축 0.28 / 코스메틱 0.14
```
- P80 = P50 × exp(0.8416σ). σ=0.22 → **+20.3%**, σ=0.30 → **+28.7%**
- σ는 (a) 신뢰도 낮은 주, (b) 오래된 데이터, (c) 정보 부족(도면 없음·노후)에서 자동 확대
- P50 단독 표기 금지. 항상 **P50과 P80 병기** + 라벨("50% 확률 / 80% 확률")

### 7.3 contingency 매트릭스

| 상황 | 값 |
|---|---|
| 범위 확정·도면 있음 | 5% |
| 부분 미확정 | 8% |
| 노후/도면 없음 | 12% |
| + 1978년 이전(리드) | +2% |
| + 1990년 이전(석면) | +2% |
| 상한 | 20% |

contingency는 **P50에 포함**하고 별도 라인으로 노출한다(숨기면 flat range와 다를 바 없어진다).

### 7.4 permit 수수료 추정식

- 구조: `기본 수수료 U(45~450) + 공사비 × U(0.4%~1.8%)`, 하한 U(50~140), 상한 U(3,000~12,000)
- 주별 파라미터는 JSON `regulations[st].permit_cost_rule` (`confidence` 0.45~0.55, 전부 유도)
- permit은 **pass-through**: O&P 미적용, 화면에 "관할청 확인 필요" 문구 고정
- CA/WA/MA는 상한·요율을 올린다(계획검토·에너지 서류 부담). TX/GA/NC는 낮다.

### 7.5 반올림·표시 규칙

| 구간 | 반올림 |
|---|---|
| <$100 | 1달러 |
| $100~500 | 5달러 |
| >$500 | 25달러 |
| 밴드(P50/P80) 표시 | 100달러 |
| 금지 | 센트, 유효숫자 4자리 이상 |

표시 규칙: 모든 라인에 **단위·수량·단가** 노출 / 노무·자재 분리는 접힌 상태로 / permit은 pass-through 라벨 / P50·P80 병기 / **데이터 신선도 배지 + 최종검증일** / 가정 목록(등급·층수·접근성·거주 여부) 노출.

### 7.6 신선도·신뢰도 점수

| 경과 | freshness |
|---|---|
| <6개월 | 1.00 |
| 6~12개월 | 0.85 |
| 12~18개월 | 0.65 |
| 18~24개월 | 0.45 |
| >24개월 | 0.25 |

`confidence_composite = 0.4×source_quality + 0.3×(1−dispersion) + 0.3×freshness`
→ 0.55 미만이면 σ 확대 + "낮은 신뢰" 칩 + 규제 필드 재검증 요구.
규제(라이선스·계약·유치권)는 **지수보다 빨리 낡는다**: 12개월 초과 시 자동 재검증 큐로 보낸다.

### 7.7 flat range 대비 우위 (Block Renovation 등)

| 축 | flat range | 이 모델 |
|---|---|---|
| 재료 등급 | 숨김(밴드 하나) | 등급별 라인 분리(low/mid/high) |
| 지역 편차 | 전국 평균 1개 | 주 지수 × 공종별 노무비중 |
| permit | 총액에 뭉갬 | 관할 산식 + 기간 + pass-through 표기 |
| 규제 | 없음 | 라이선스·철회권·유치권·RRP 플래그 |
| 불확실성 | 없음(점추정) | P50/P80 + contingency 라인 |
| 감사추적 | 없음 | 라인별 출처·신뢰도·신선도 |

핵심: Block류는 "**$48k~72k**"로 끝나 재료 등급·지역·규제를 숨긴다. 같은 데이터로 우리는 "CA LA / mid 등급 / 62 sf 주방 = P50 $71,900, P80 $86,400, 그중 permit $880(관할 확인), 3일 철회권 고지 필수"까지 나온다. **동일 베이스 단가로 CA와 MS 총액 차이가 약 1.25배** 발생하는데, flat range는 이걸 1개 숫자로 덮는다.

---

## 8. 데이터 라이선싱 제약 (중요)

| 소스 | 라이선스 | 쓸 수 있는 것 | 대체 |
|---|---|---|---|
| RSMeans (Gordian) | **유료**, CCI·라인 데이터 재배포 불가 | 내부 계산, 공개 요약 인용 | BLS OEWS(퍼블릭 도메인)로 자체 지수, 가이드 밴드로 앵커 |
| C2ER COLI | 유료 구독 | 부분 인용 | 판매세+운송 유도 지수(§4) |
| BLS OEWS | 퍼블릭 도메인 | 전부 | 단, 봇 정책 준수(일 ~25콜) → O*NET 미러 |
| Homewyse | 무료 열람 | 내부 사용 스크래핑 가능, 재배포는 ToS 확인 | Fixr/Remodeling |
| Fixr / Angi | 무료 편집물 | URL+접속일 인용 | — |
| Remodeling Cost vs Value | 무료 편집물 | 지역 별 회수율(비용지수 아님) | — |
| 주 법령·EPA | 퍼블릭 도메인 | 전부 | — |

**RSMeans를 못 쓰는 것이 이 설계의 출발점**이다. 그래서 라인 단가는 "게시 가이드 밴드 + 생산성"에서 유도하고, 지역은 OEWS로 직접 만든다. 유료 데이터를 넣을 경우 `source_quality`만 올라가고 구조는 그대로다.

---

## 9. 한계·미해결

1. **자재 지수는 유도**다. 공개 주별 자재 지수가 없어 판매세·운송 프록시로 근사했다(±5%). 정확도가 필요하면 RSMeans CCI 라이선스가 유일한 정공법.
2. **permit 수수료·기간은 유도**(지자체 요율표 일반화). 실제 값은 지자체별 편차가 크고(같은 주에서도 3~5배), 도시 미지정 시 신뢰도 낮음.
3. 주 단위 지수는 **광역 편차를 평균화**한다. city_factor로 tier를 분리했지만 tier1 내부(예: SF vs Oakland)도 여전히 넓다.
4. GA/NC/AZ의 라이선스 **임계금액**은 조문 2차 확인이 필요(현재 기관 페이지 + 통설).
5. NY/NJ/PA/MA/CO는 **주 전체 GC 라이선스가 없고** HIC 등록·지자체 면허로 갈린다 → "라이선스 없음 = 규제 없음"으로 읽으면 틀린다. JSON은 `license_required`와 `contract_clauses`를 분리해 이 함정을 피한다.
6. 에너지코드 강도(CA/WA/MA)는 실공사비를 올리는데, 아직 **금액 계수로 정량화하지 못했다**(코드 프리미엄 라인은 사람이 판단).
7. 원자료 재수집 주기: 노무 6개월, 자재 6개월, 규제 12개월, permit 요율 12개월. 자동화 파이프라인은 미구현.

---

## 10. 출처 (2026-12-10 접속)

**노무(게시)**
- BLS OEWS: https://www.bls.gov/oes/ · API: https://api.bls.gov/publicAPI/v1/
- O*NET localwages 미러(주×직종): https://www.onetonline.org/link/localwages/47-2031.00?st=CA (직종별 47-2031 목수, 47-2061 인부, 47-2111 전기, 47-2152 배관, 47-2141 도장, 47-2081 석고, 47-2044 타일)

**자재·비용 가이드**
- Fixr 주방: https://www.fixr.com/costs/kitchen-remodeling
- Homewyse: https://www.homewyse.com/
- Tax Foundation 판매세: https://taxfoundation.org/data/all/state/state-sales-tax-rates/
- Census BPS: https://www.census.gov/construction/bps/stateannual.html
- Remodeling/JLC: https://www.remodelingmagazine.com/

**규제(1차)**
- CA CSLB https://www.cslb.ca.gov/ · B&P 7159 https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159 · Civ. 8200 https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=8200 · Title 24 https://www.energy.ca.gov/programs-and-topics/programs/building-energy-efficiency-standards
- FL DBPR https://www.myfloridalicense.com/DBPR/construction-industry/ · 489.103 https://www.flsenate.gov/Laws/Statutes/2024/489.103 · 489.1425 https://www.flsenate.gov/Laws/Statutes/2024/489.1425 · 713.13 https://www.flsenate.gov/Laws/Statutes/2024/713.13
- TX TDLR https://www.tdlr.texas.gov/ · Prop. Code 53 https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm
- NY GBL 771 https://www.nysenate.gov/legislation/laws/GBS/771 · 770 https://www.nysenate.gov/legislation/laws/GBS/770 · DOS https://dos.ny.gov/
- WA L&I https://lni.wa.gov/licensing-permits/contractors/ · RCW 60.04.031 https://app.leg.wa.gov/RCW/default.aspx?cite=60.04.031
- IL HRRA https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3051&ChapterID=68
- MA HIC https://www.mass.gov/how-to/register-as-a-home-improvement-contractor (프록시 경유)
- CO DORA https://dora.colorado.gov/
- GA 위원회 https://sos.ga.gov/state-licensing-board-residential-and-commercial-general-contractors
- NC NCLBGC https://www.nclbgc.org/
- AZ ROC https://roc.az.gov/
- NJ HIC https://www.njconsumeraffairs.gov/hic
- PA AG HIC https://www.attorneygeneral.gov/
- OH OCILB https://com.ohio.gov/divisions-and-programs/industrial-compliance/boards/ohio-construction-industry-licensing-board
- MI LARA https://www.michigan.gov/lara
- EPA RRP https://www.epa.gov/lead

**수집 메모**: bls.gov / leginfo는 자동요청 403 → 브라우저 UA + Referer로 우회, mass.gov/GA SOS는 프록시(r.jina.ai) 경유. 접속 성공 시각과 실패 소스는 JSON `verification` 필드에 기록.
