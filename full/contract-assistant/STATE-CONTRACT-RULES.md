# State contract rules — CA / TX / FL / NY / WA

> Data file: `state-contract-rules.json`. 1차 출처(법령·기관)만 링크합니다. 봇 차단으로 원문 확인 실패한 항목은 **unverified**로 표기했습니다.

## 표기 규칙

| status | 의미 |
|---|---|
| `verified` | 이 세션에서 해당 조문/기관 페이지를 실제로 열어 문구 확인 |
| `unverified` | 요건은 알려져 있으나 1차 페이지를 열지 못함(차단·미확인) |
| `not-statutory` | 법령 강제 아님, 기관 권장 또는 실무 기준 |

## 3줄 요약

1. 5개 주 모두 **서면 계약 + 유치권 고지** 계열 요건이 있습니다. CA·FL·WA는 계약서 안에 들어가야 하는 **법정 문구**가 있어 그대로 복사해야 합니다.
2. CA는 선금 상한(1,000달러 또는 10퍼센트 중 작음)과 3일/5일 철회권이 강제이고, FL은 공사 전 NOC 등기·게시가 소유자 의무입니다.
3. WA는 고지서를 안 주면 **시공사의 유치권 주장 자체가 막히고**, TX는 홈스테드 계약에 부부 공동서명·등기가 필요합니다.


## 주별 요약

- **CA** — 캘리포니아 · 규칙 14건 · B&P 7159는 500달러 초과 홈임프루브먼트 계약에 서면 요건을 겁니다. 위반은 징계 사유이고, 철회권 고지 누락은 CSLB 불만 접수 근거입니다.
- **TX** — 텍사스 · 규칙 6건 · 텍사스는 주 전역 종합건설 면허가 없습니다. 대신 주택(홈스테드) 개량 계약에는 Prop. Code 53.254의 서면·부부 공동서명·등기 요건과 53.255 공개서가 걸립니다.
- **FL** — 플로리다 · 규칙 4건 · 플로리다의 핵심은 713.13 Notice of Commencement(공사 전 등기·게시)와 713.015의 계약 전면 유치권 고지입니다. 2,500달러 초과 주거 계약에는 12포인트 대문자 굵은 글씨 고지가 강제됩니다.
- **NY** — 뉴욕 · 규칙 8건 · GBL 36-A는 주거 개량 계약에 서면 요건과 3일 철회권을 겁니다. Lien Law 71-A는 착공 전 선금의 에스크로 예치를 요구합니다.
- **WA** — 워싱턴 · 규칙 4건 · 워싱턴은 등록(L&I)과 1,000달러 이상 공사 전 '고객 고지서(18.27.114)'가 핵심입니다. 고지서를 주지 않으면 유치권 주장 자체가 막힙니다.


---

# CA — 캘리포니아

- 면허 필요: **True**
- 면허/등록 기관: CSLB
- 오너빌더: 부분 (면허 없이 자가 시공 가능, 7159 적용 시 서면계약 의무)
- 철회권: 3영업일 (고령자 5일) / 긴급재난 복구 계약

B&P 7159는 500달러 초과 홈임프루브먼트 계약에 서면 요건을 겁니다. 위반은 징계 사유이고, 철회권 고지 누락은 CSLB 불만 접수 근거입니다.

## `CA-BPC-7159-WRITTEN-SCOPE` — 서면 계약·공사 범위 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(b),(d)(7)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract above 500 dollars must be in writing, signed by both parties before work starts, with the heading 'Description of the Project and Description of the Significant Materials to be Used and Equipment to be Installed'.

**요건(KO):** 500달러를 넘는 계약은 서면이어야 하고, 착공 전에 양쪽이 서명해야 합니다. '공사 및 주요 자재·장비 설명' 표제 아래 범위를 적어야 합니다.

- 적용: aggregate price > $500 · 삽입 위치: 본문 'Description of the Project' 항목 + 별첨 A
- 검사: check scope heading exists and each item has brand/model
- 위반 시: 징계 사유(7159(a)(5)); 범위 불명확 시 소비자 입증 부담
- 주의: 서면 형식 흠결은 CSLB 징계 사유이지만 계약 자체를 무효로 만들지는 않습니다. 변호사 검토로 확정하세요.

## `CA-BPC-7159-PRICE-SCHEDULE` — 계약가·진행 지급 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(d)(5)(6),(9)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must carry the heading 'Contract Price' with the amount in dollars and cents, plus a 'Schedule of Progress Payments' where each payment names the completed phase and both parties see the statutory 12-point notice that billing ahead of work is against the law.

**요건(KO):** 계약서에 '계약가' 표제와 달러·센트 금액을 적고, '진행 지급 일정'에는 회차마다 완료 공정을 적어야 합니다. 완료 전 청구 금지 문구도 12포인트로 넣어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 본문 계약가·지급 일정 절
- 검사: check for 'Contract Price' heading and per-phase payment lines
- 위반 시: 징계 사유; 완료 전 청구 분쟁 시 소비자 유리
- 주의: 지급 일정을 공정 대신 날짜로만 적으면 요건 흠결 논란이 생깁니다.

## `CA-BPC-7159-DEPOSIT-CAP` — 선금 상한 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(d)(8)(C)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Deposit may not exceed the lesser of 1,000 dollars or 10 percent of the contract price, and the contract must carry that notice in 12-point bold type.

**요건(KO):** 선금은 1,000달러와 계약가의 10퍼센트 중 작은 금액을 넘을 수 없고, 그 문구를 12포인트 굵은 글씨로 넣어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 선금 절
- 검사: compute deposit amount vs min(1000, 0.10 * price)
- 위반 시: 징계 사유; 초과분은 소비자가 즉시 반환 청구 가능
- 주의: 서비스·수리 계약(7159.10~7159.14)은 별도 규정이 적용되어 상한이 달라질 수 있습니다.

## `CA-BPC-7159-CHANGE-ORDER` — 변경주문 절차 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(c)(5),(d)(13),(e)(3)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** A change-order form must be part of the contract. A change binds only if it is written and signed by both parties before the changed work starts, and it must state scope, price change, and effect on payments and completion.

**요건(KO):** 변경주문서 서식이 계약서에 포함되어야 합니다. 변경 공사 전에 양쪽이 서명한 서면만 효력이 있고, 범위·금액 증감·지급 및 완공일 영향이 적혀야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 본문 변경 절 + 빈 변경주문서 서식
- 검사: check form attached and signature-before-work sentence
- 위반 시: 구두 변경은 집행 불가(불법원인급부 예외 논의 있음)
- 주의: 요건 흠결 변경도 부당이득 반환 청구는 가능합니다(7159(e)(3)(C)).

## `CA-BPC-7159-CHANGE-NOTICE` — 추가공사 고지 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(e)(3)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must carry the statutory notice that the buyer may refuse extra work without written authorisation and that unbilled extras are unenforceable.

**요건(KO):** 계약서에는 서면 승인 없는 추가 공사를 거절할 수 있고, 요건 없는 추가비는 집행할 수 없다는 법정 고지를 넣어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 추가공사 고지 절
- 검사: check notice text present near change section
- 위반 시: 징계 사유; 추가비 청구 방어
- 주의: 고지는 7159(e)(3) 문구를 그대로 쓰는 것이 가장 안전합니다.

## `CA-BPC-7159-START-COMPLETION` — 착공·완공 시기 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(d)(10)(11)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must define substantial commencement, and must carry 'Approximate Start Date' and 'Approximate Completion Date' headings with dates.

**요건(KO):** 실질 착공의 의미를 정의하고, '대략 착공일'과 '대략 완공일' 표제 아래 날짜를 적어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 일정 절
- 검사: check both headings and dates present
- 위반 시: 징계 사유; 지연 입증 자료
- 주의: '대략(approximate)'이므로 지체상금은 별도 조항으로 정해야 합니다.

## `CA-BPC-7159-LICENSE-NUMBER` — 면허 번호 표기 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(d)(1),(2)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must show the contractor's name, business address, and licence number, plus the home improvement salesperson name and registration number where one solicited the job.

**요건(KO):** 계약서에 시공사 이름·사업장 주소·면허 번호를 적고, 영업사원이 계약을 따냈다면 그 이름과 등록 번호도 적어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 당사자 표시란
- 검사: regex licence number; cross-check CSLB lookup
- 위반 시: 무면허 계약은 소비자 구제 수단 축소
- 주의: 면허 상태는 CSLB에서 직접 조회하세요. 앱은 조회 링크만 제공합니다.

## `CA-BPC-7159-CGL-NOTICE` — 책임보험 고지 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(e)(1)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must carry a 'Commercial General Liability Insurance (CGL)' notice stating coverage, carrier and phone, or that the contractor carries none.

**요건(KO):** 계약서에는 '상업일반배상책임보험' 고지를 넣어 보험사·전화번호 또는 미가입 사실을 적어야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 보험 고지 절
- 검사: check CGL notice with carrier or 'does not carry'
- 위반 시: 징계 사유; 보험 없는 시공사 식별
- 주의: CGL 고지는 보험 가입을 강제하지 않습니다. 미가입 표시도 적법합니다.

## `CA-BPC-7159-CANCEL-3DAY` — 3일 철회권 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(e)(6)(B)(i); Civ. Code §§ 1689.5-1689.14  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Contract must attach the 'Three-Day Right to Cancel' notice in 12-point bold type next to the signature line, with a detachable cancellation form, unless an exception applies.

**요건(KO):** 서명란 바로 옆에 12포인트 굵은 글씨의 '3일 철회권' 고지와 분리 가능한 해지 양식을 붙여야 합니다. 예외 사유가 있으면 생략할 수 있습니다.

- 적용: all 7159 contracts unless exception · 삽입 위치: 서명란 인접
- 검사: check notice + cancellation form + owner acknowledgement
- 위반 시: 철회권 고지 누락 시 CSLB 불만 접수 가능(7159(a)(6))
- 주의: 예외: 시공사 사업장에서 협상, 7일 철회권 대상(재난 복구), 알람업 계약 등. 65세 이상은 5일.

## `CA-BPC-7159-CANCEL-5DAY-SENIOR` — 5일 철회권(고령자) · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(e)(6)(B)(ii),(C)(II)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** For a buyer who is a senior citizen the notice reads 'five' and 'fifth' instead of 'three' and 'third'.

**요건(KO):** 소유자가 고령자이면 고지의 '3일·셋째 날'을 '5일·다섯째 날'로 바꿔야 합니다.

- 적용: buyer is a senior citizen · 삽입 위치: 철회권 고지
- 검사: branch notice text on age flag
- 위반 시: 고지 오기 시 철회권 행사 분쟁
- 주의: 고령자 판정 기준은 7159(e)(6) 및 관련 조항을 확인하세요.

## `CA-CIV-8200-PRELIM-NOTICE` — 예비통지(20일) · `verified`

**근거:** Cal. Civ. Code § 8200  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=8200

**요건(EN):** Before recording a lien, a claimant who lacks a direct contract with the owner must give preliminary notice to the owner and the direct contractor; a direct contractor need only notice the construction lender.

**요건(KO):** 유치권 등기 전에, 소유자와 직접 계약이 없는 청구권자는 소유자와 원도급자에게 예비통지를 해야 합니다. 원도급자는 대출기관에만 통지하면 됩니다.

- 적용: all private works with lien exposure · 삽입 위치: 계약서 부속 '유치권 경고' 고지
- 검사: check mechanics lien warning includes 20-day preliminary notice text
- 위반 시: 예비통지 없으면 유치권·지급정지 통지 무효
- 주의: 7159(e)(4)는 이 '유치권 경고' 전문을 계약서에 넣도록 요구합니다.

## `CA-CIV-8132-CONDITIONAL-WAIVER` — 조건부 유치권 포기서 · `verified`

**근거:** Cal. Civ. Code § 8132 (forms), §§ 8132-8138  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=8132

**요건(EN):** A progress-payment waiver is void unless it follows the statutory conditional form, which takes effect only when payment is received.

**요건(KO):** 진행 지급 포기서는 법정 조건부 서식이 아니면 무효입니다. 이 서식은 지급을 받아야 효력이 생깁니다.

- 적용: all progress payments · 삽입 위치: 지급 조건 문서
- 검사: check statutory form title and 'effective on receipt of payment'
- 위반 시: 무조건부 서식 선서명 시 지급 전 권리 상실
- 주의: 서식은 8132(진행)·8134(무조건부 진행)·8136(조건부 최종)·8138(무조건부 최종)입니다.

## `CA-BPC-7159-WARRANTY` — 하자보증 · `not-statutory`

**근거:** CSLB guidance (no statutory minimum warranty term)  
**출처:** https://www.cslb.ca.gov/

**요건(EN):** 7159 does not set a warranty term, so the contract must state the term, the response deadline, and what is excluded.

**요건(KO):** 7159는 보증 기간을 정하지 않습니다. 따라서 계약서에 기간·응답 기한·제외 범위를 직접 적어야 합니다.

- 적용: recommended · 삽입 위치: 보증 절
- 검사: check term in months and response deadline
- 위반 시: 보증 없으면 하자 보수는 협상 사안
- 주의: CSLB 안내는 1년 보증을 권장하지만 강제는 아닙니다.

## `CA-BPC-7159-REQUIREMENTS` — 총칙·징계 · `verified`

**근거:** Cal. Bus. & Prof. Code § 7159(a)(5),(c)  
**출처:** https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159

**요건(EN):** Failure to give the required information, notices and disclosures is cause for discipline. Text must be at least 10-point, legible, with 10-point bold headings.

**요건(KO):** 필수 정보·고지·공개를 빠뜨리면 징계 사유입니다. 글자는 10포인트 이상이어야 하고 표제는 10포인트 굵은 글씨여야 합니다.

- 적용: all 7159 contracts · 삽입 위치: 서식 전체
- 검사: check font size and heading weights
- 위반 시: 징계, CSLB 조사
- 주의: 10포인트 요건은 인쇄 서식 기준입니다. 전자문서 글자 크기도 같게 맞추세요.


---

# TX — 텍사스

- 면허 필요: **False**
- 면허/등록 기관: 없음(주 전역 종합건설 면허 없음, 지자체·전문면허만)
- 오너빌더: 가능
- 철회권: None영업일

텍사스는 주 전역 종합건설 면허가 없습니다. 대신 주택(홈스테드) 개량 계약에는 Prop. Code 53.254의 서면·부부 공동서명·등기 요건과 53.255 공개서가 걸립니다.

## `TX-PROP-53-254-WRITING` — 홈스테드 서면계약 · `verified`

**근거:** Tex. Prop. Code § 53.254(a)-(e)  
**출처:** https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm#53.254

**요건(EN):** To fix a lien on a homestead the contract must be written, signed before material or labour is furnished, signed by both spouses if the owner is married, and filed with the county clerk.

**요건(KO):** 홈스테드에 유치권을 성립시키려면 계약이 서면이어야 하고, 자재·노무 제공 전에 서명해야 하며, 혼인 중이면 부부가 함께 서명하고 카운티 서기에게 등기해야 합니다.

- 적용: homestead property · 삽입 위치: 계약 본문 + 카운티 등기
- 검사: check both spouse signatures and recording stamp
- 위반 시: 유치권 불성립 위험, 부부 일방 서명 시 방어 가능
- 주의: 등기 요건은 유치권 성립 요건입니다. 계약 유효 요건과 구분하세요.

## `TX-PROP-53-255-DISCLOSURE` — 법정 공개서 · `verified`

**근거:** Tex. Prop. Code § 53.255  
**출처:** https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm#53.255

**요건(EN):** Before the residential construction contract is signed, the contractor must deliver the statutory 'Know your rights' disclosure statement, including the 10 percent retainage warning.

**요건(KO):** 주거 건설 계약 서명 전에 시공사는 '권리와 책임' 법정 공개서를 교부해야 하며, 여기에는 10퍼센트 유보 경고가 포함됩니다.

- 적용: residential construction contract · 삽입 위치: 계약 부속 공개서
- 검사: check disclosure delivered and signed receipt
- 위반 시: 미교부가 유치권을 무효화하지는 않음(53.255(c))
- 주의: 공개서 문구는 '실질적으로 유사'하면 되지만 원문 사용이 안전합니다.

## `TX-PROP-53-256-SUBLIST` — 하도급 목록 · `verified`

**근거:** Tex. Prop. Code § 53.256  
**출처:** https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm#53.256

**요건(EN):** Before construction starts the contractor must give the owner a list of subcontractors and suppliers, and update it when new ones are added, unless the owner waives the list in writing.

**요건(KO):** 착공 전에 시공사는 하도급·자재상 목록을 주고, 추가되면 갱신해야 합니다. 소유자가 서면으로 포기하면 예외입니다.

- 적용: residential construction · 삽입 위치: 계약 부속 목록
- 검사: check list or written waiver
- 위반 시: 목록 없으면 지급 전 하도급 확인 불가
- 주의: 포기증서에 서명하면 목록을 받을 권리가 사라집니다.

## `TX-PROP-53-259-BILLS-PAID` — 미지급금 없음 확인서 · `verified`

**근거:** Tex. Prop. Code § 53.259  
**출처:** https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm#53.259

**요건(EN):** The contractor must give a bills-paid affidavit at final completion and before final payment.

**요건(KO):** 시공사는 최종 완공 시, 그리고 잔금 지급 전에 미지급금 없음 확인서(affidavit)를 줘야 합니다.

- 적용: residential construction · 삽입 위치: 잔금 지급 조건
- 검사: check affidavit as final-payment condition
- 위반 시: 확인서 없이 잔금 지급 시 유치권 위험
- 주의: 확인서에 미지급 항목이 적히면 그 금액만큼 유보하세요.

## `TX-PROP-53-284-WAIVER` — 법정 유치권 포기서 · `verified`

**근거:** Tex. Prop. Code §§ 53.281-53.284  
**출처:** https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm#53.284

**요건(EN):** Waivers must follow the statutory conditional or unconditional forms, or the four statutory affidavits; a waiver is void if it does not.

**요건(KO):** 포기서는 법정 조건부·무조건부 서식 또는 4종 법정 진술서를 따라야 하며, 아니면 무효입니다.

- 적용: all lien waivers · 삽입 위치: 지급 조건 문서
- 검사: check statutory form title
- 위반 시: 비법정 서식 포기서는 효력 다툼
- 주의: 53.281은 법정 서식이 아닌 포기서를 무효로 봅니다.

## `TX-NO-STATE-LICENSE` — 주 전역 면허 없음 · `unverified`

**근거:** Texas Dept. of Licensing and Regulation (TDLR) — no statewide general contractor licence  
**출처:** https://www.tdlr.texas.gov/

**요건(EN):** Texas issues no statewide general contractor licence, so the contract should still carry a licence number for any trade that the state or city licenses (electrical, plumbing, HVAC, mold).

**요건(KO):** 텍사스에는 주 전역 종합건설 면허가 없습니다. 다만 전기·배관·냉난방·곰팡이 제거처럼 주나 시가 면허를 요구하는 공종은 계약서에 면허 번호를 적어야 합니다.

- 적용: all TX contracts · 삽입 위치: 면허 표시란
- 검사: check trade licence numbers where the trade is regulated
- 위반 시: 무면허는 형사 문제가 아니라 계약 집행·구제 문제
- 주의: TDLR 페이지가 이 세션에서 확인되지 않아 unverified로 표기합니다.


---

# FL — 플로리다

- 면허 필요: **True**
- 면허/등록 기관: DBPR / CILB
- 오너빌더: 가능(489.103(7), 직접 감독·거주 요건)
- 철회권: None영업일

플로리다의 핵심은 713.13 Notice of Commencement(공사 전 등기·게시)와 713.015의 계약 전면 유치권 고지입니다. 2,500달러 초과 주거 계약에는 12포인트 대문자 굵은 글씨 고지가 강제됩니다.

## `FL-713-13-NOC` — Notice of Commencement · `verified`

**근거:** Fla. Stat. § 713.13(1)(a),(d),(2)  
**출처:** https://www.flsenate.gov/Laws/Statutes/2024/0713.13

**요건(EN):** Before work starts the owner (or agent) must record a Notice of Commencement with the clerk and post a certified copy on site. It must be signed by the owner personally, and the first inspection requires it.

**요건(KO):** 공사 전에 소유자(또는 대리인)가 카운티 서기에게 공사개시통지를 등기하고 인증 사본을 현장에 게시해야 합니다. 소유자가 직접 서명해야 하며, 첫 검사 전에 필요합니다.

- 적용: improvements to real property unless exempt · 삽입 위치: 계약 부속 NOC 서식 + 등기
- 검사: check NOC recorded before first inspection and copy posted
- 위반 시: 공사개시통지 효력기간(1년) 만료 후 지급은 부적정 지급
- 주의: 90일 내 착공하지 않으면 통지가 무효입니다(713.13(2)).

## `FL-713-015-LIEN-NOTICE` — 계약 전면 유치권 고지 · `verified`

**근거:** Fla. Stat. § 713.015(1)  
**출처:** https://www.flsenate.gov/Laws/Statutes/2024/0713.015

**요건(EN):** Any direct contract over 2,500 dollars for a dwelling of up to four units must carry the statutory construction-lien notice in at least 12-point capitalised boldface on the front page or a separate signed and dated page.

**요건(KO):** 4세대 이하 주거에 관한 2,500달러 초과 직계약에는 법정 유치권 고지를 12포인트 대문자 굵은 글씨로 앞면 또는 소유자가 서명·날짜를 적은 별지에 넣어야 합니다.

- 적용: direct contract > $2,500, ≤ 4 units · 삽입 위치: 앞면 또는 별지
- 검사: check 12pt caps bold notice and owner signature/date
- 위반 시: 미교부는 유치권 집행을 막지 않으나 소비자 방어 약화
- 주의: 오너가 489장 면허자이거나 택지 분양업자이면 적용 제외입니다(713.015(2)(c)).

## `FL-489-103-OWNER-BUILDER` — 오너빌더 예외 · `verified`

**근거:** Fla. Stat. § 489.103(7)(a),(b),(c)  
**출처:** https://www.flsenate.gov/Laws/Statutes/2024/0489.103

**요건(EN):** An owner may act as own contractor for a one- or two-family residence for own use, with direct onsite supervision, personal permit signature and a signed owner-builder disclosure; resale within one year creates a presumption of building for sale.

**요건(KO):** 소유자는 자가 거주 목적의 1~2세대 주택에서 직접 현장 감독, 직접 허가 신청 서명, 오너빌더 공개서 서명을 조건으로 자기 계약자가 될 수 있습니다. 완공 후 1년 내 매도하면 매매 목적 추정이 생깁니다.

- 적용: owner acts as contractor · 삽입 위치: 허가 신청 + 공개서
- 검사: check owner-builder disclosure signed and permit in owner name
- 위반 시: 허가 명의 소유자 = 기록상 책임자, 보험 미적용 위험
- 주의: 오너빌더는 근로자 산재·FICA 의무를 직접 집니다.

## `FL-713-20-WAIVER` — 유치권 포기·말소 · `verified`

**근거:** Fla. Stat. § 713.20  
**출처:** https://www.flsenate.gov/Laws/Statutes/2024/0713.20

**요건(EN):** A lien waiver is enforceable only to the extent of the amount paid, unless the waiver says otherwise, and no waiver is enforceable until the lienor receives a copy of the waiver.

**요건(KO):** 유치권 포기서는 명시가 없으면 실제 지급액 한도에서만 효력이 있고, 청구권자가 포기서 사본을 받기 전에는 집행할 수 없습니다.

- 적용: all waivers · 삽입 위치: 지급 조건 문서
- 검사: check cash/cheque amount on the waiver matches payment
- 위반 시: 지급 전 포기서는 제한 효력
- 주의: 713.015는 지급 전 '서면 말소서'를 계약에 넣도록 권고합니다.


---

# NY — 뉴욕

- 면허 필요: **지역별 (NYC는 HIC 면허 필수, 주 전역은 아님)**
- 면허/등록 기관: NYC DCWP(구 DCA) / 카운티
- 오너빌더: 가능
- 철회권: 3영업일

GBL 36-A는 주거 개량 계약에 서면 요건과 3일 철회권을 겁니다. Lien Law 71-A는 착공 전 선금의 에스크로 예치를 요구합니다.

## `NY-GBL-771-REQUIREMENTS` — 서면 계약 요건 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(a)-(g), (2)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** Every home improvement contract must be written, signed by all parties, legible and in plain English, and must state names and licence number, start and completion dates or estimates, work and materials description, and a payment schedule tied to completion.

**요건(KO):** 모든 주거개량 계약은 서면이고 모든 당사자가 서명해야 하며, 읽기 쉽고 평이한 영어여야 합니다. 이름·면허 번호, 착공·완공 예정일, 공사·자재 설명, 완료에 연동된 지급 일정을 적어야 합니다.

- 적용: all home improvement contracts · 삽입 위치: 계약 본문 전체
- 검사: check all of 771(1)(a)-(g) items present
- 위반 시: GBL 772 사기 추정, 774 검찰총장 금지청구
- 주의: 완공일은 '실질 완공 예정일'로 적고, 확정 완공일 여부를 별도 표시해야 합니다(771(1)(b)).

## `NY-GBL-771-SCOPE` — 공사·자재 설명 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(c)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** The writing must describe the work and the materials, including make and model number or other identifying information.

**요건(KO):** 계약서에는 공사와 자재를 설명하고, 제조사·모델 번호 등 식별 정보를 적어야 합니다.

- 적용: all home improvement contracts · 삽입 위치: 별첨 A
- 검사: check brand/model per item
- 위반 시: 771 위반, 검찰총장 조치 대상
- 주의: '동급품'으로 대체 허용 시 등급 기준을 함께 적으세요.

## `NY-GBL-771-DATES` — 착공·완공일 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(b)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** The writing must give approximate or estimated start and substantial completion dates, state contingencies, and state whether a definite completion date is of the essence.

**요건(KO):** 계약서에는 착공·실질완공의 예정일, 일정에 영향을 주는 사유, 확정 완공일이 본질적 조건인지 여부를 적어야 합니다.

- 적용: all home improvement contracts · 삽입 위치: 일정 절
- 검사: check dates, contingencies, and 'time of the essence' flag
- 위반 시: 771 위반
- 주의: '본질적 조건'으로 표시하면 지연이 계약 위반이 됩니다. 지체상금과 함께 검토하세요.

## `NY-GBL-771-PROGRESS-PAYMENTS` — 진행 지급 일정 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(f)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** Progress payments must be scheduled with a dollar amount and the state of completion before each payment, and must bear a reasonable relationship to work done or materials bought.

**요건(KO):** 진행 지급은 회차별 금액과 그 전에 완료되어야 할 공정을 적어야 하고, 실제 공사·자재와 합리적 관련이 있어야 합니다.

- 적용: contracts with progress payments · 삽입 위치: 지급 일정 절
- 검사: check per-payment completion state
- 위반 시: 771 위반
- 주의: 시간제 지급은 진행 지급으로 보지 않습니다(771(1)(g)).

## `NY-GBL-771-LICENSE` — 면허 번호 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(a)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** The contract must show the contractor's name, address, telephone number and licence number where applicable.

**요건(KO):** 계약서에는 시공사 이름·주소·전화번호와, 해당되는 경우 면허 번호를 적어야 합니다.

- 적용: all home improvement contracts · 삽입 위치: 당사자 표시란
- 검사: check name/address/phone/licence fields
- 위반 시: 771 위반
- 주의: NYC에서는 HIC 면허가 필수이므로 '해당 없음'으로 두면 안 됩니다.

## `NY-GBL-771-CANCEL-3DAY` — 3영업일 철회권 · `verified`

**근거:** N.Y. Gen. Bus. Law § 771(1)(h)  
**출처:** https://www.nysenate.gov/legislation/laws/GBS/771

**요건(EN):** The contract must notice the owner's right to cancel until midnight of the third business day after signing; emergency waivers need a handwritten signed statement.

**요건(KO):** 계약서에는 서명 후 3영업일 자정까지 철회할 수 있다는 고지를 넣어야 합니다. 긴급 예외는 소유자 자필 진술서가 필요합니다.

- 적용: all home improvement contracts · 삽입 위치: 서명란 인접
- 검사: check cancellation notice and method
- 위반 시: 771 위반, 철회권 분쟁
- 주의: 시공사 사업장에서만 협상한 계약에도 GBL 771(1)(h) 고지는 필요합니다.

## `NY-LIEN-71A-ESCROW` — 선금 에스크로 · `verified`

**근거:** N.Y. Lien Law § 71-A(4)(a),(b),(g)  
**출처:** https://www.nysenate.gov/legislation/laws/LIE/71-A

**요건(EN):** Progress payments received before substantial completion must be deposited in a separate escrow account within five business days, or secured by bond, indemnity contract or irrevocable letter of credit delivered within ten business days.

**요건(KO):** 실질 완공 전에 받은 진행 지급금은 5영업일 안에 별도 에스크로 계좌에 예치해야 하고, 아니면 10영업일 안에 보증서·배상계약·취소불능신용장으로 담보해야 합니다.

- 적용: contracts with pre-completion payments · 삽입 위치: 지급 절
- 검사: check escrow sentence or bond alternative
- 위반 시: 71-A(4)(g) 위반, 횡령 시 Lien Law 79-A
- 주의: 계약서에 예치 은행명을 적으면 통지 의무가 면제됩니다.

## `NY-NYC-HIC-LICENSE` — NYC 홈임프루브먼트 면허 · `unverified`

**근거:** NYC Admin. Code § 20-387 et seq.; NYC DCWP Home Improvement Contractor licence  
**출처:** https://www.nyc.gov/site/dca/businesses/license-checklist-contractor.page

**요건(EN):** In New York City a home improvement contractor must hold a DCWP Home Improvement Contractor licence, and the licence number must appear on the contract and in advertising.

**요건(KO):** 뉴욕시에서 주거개량 시공사는 DCWP 홈임프루브먼트 면허가 있어야 하고, 면허 번호를 계약서와 광고에 표시해야 합니다.

- 적용: work in NYC · 삽입 위치: 당사자 표시란
- 검사: check HIC licence number and DCWP lookup
- 위반 시: 무면허 시공은 소비자 구제 축소, 벌칙
- 주의: nyc.gov가 봇 차단(403)으로 이 세션에서 원문 확인 실패. unverified로 표기합니다.


---

# WA — 워싱턴

- 면허 필요: **True**
- 면허/등록 기관: WA Dept. of Labor & Industries (L&I)
- 오너빌더: 가능(거주 목적, 임대·매매 시 제한)
- 철회권: None영업일

워싱턴은 등록(L&I)과 1,000달러 이상 공사 전 '고객 고지서(18.27.114)'가 핵심입니다. 고지서를 주지 않으면 유치권 주장 자체가 막힙니다.

## `WA-RCW-1827-REGISTRATION` — 등록 요건 · `verified`

**근거:** RCW 18.27.020, 18.27.030, 18.27.200  
**출처:** https://app.leg.wa.gov/RCW/default.aspx?cite=18.27.020

**요건(EN):** A contractor must be registered with L&I before offering or performing work, and the registration number must appear in advertising and on contracts.

**요건(KO):** 시공사는 공사를 권유·수행하기 전에 L&I에 등록해야 하고, 등록 번호를 광고와 계약서에 표시해야 합니다.

- 적용: all work requiring registration · 삽입 위치: 당사자 표시란
- 검사: check registration number and L&I lookup
- 위반 시: 미등록 시공은 유치권·소송 제한(18.27.080)
- 주의: 등록은 면허가 아니라 자격·보증 등록입니다. 무등록 업체는 유치권 행사가 막힙니다.

## `WA-RCW-1827-DISCLOSURE` — 고객 고지서 · `verified`

**근거:** RCW 18.27.114(1),(2),(4)  
**출처:** https://app.leg.wa.gov/RCW/default.aspx?cite=18.27.114

**요건(EN):** Before starting any project of 1,000 dollars or more on up to four dwellings, the contractor must give the statutory 'Notice to Customer' disclosure, and must keep the signed copy for three years.

**요건(KO):** 4세대 이하 주거의 1,000달러 이상 공사 전에 시공사는 법정 '고객 고지서'를 주고, 서명본을 3년간 보관해야 합니다.

- 적용: project >= $1,000, ≤ 4 units · 삽입 위치: 계약 부속 고지서
- 검사: check notice delivered with owner signature
- 위반 시: 고지 없으면 유치권 주장 불가(18.27.114(4)), 위반은 위반행위(infraction)
- 주의: 고지서에는 등록번호·보증금액·만료일을 채워 넣어야 합니다.

## `WA-RCW-1827-BOND-INSURANCE` — 보증·보험 · `unverified`

**근거:** RCW 18.27.040 (bond), 18.27.070 (insurance), 18.27.114(1) notice text  
**출처:** https://app.leg.wa.gov/RCW/default.aspx?cite=18.27.040

**요건(EN):** Registered contractors must post a surety bond and carry public liability and property damage insurance; the customer notice states the bond or deposit amount available for claims.

**요건(KO):** 등록 시공사는 보증보험증권을 예치하고 대인·대물 배상책임보험에 들어야 합니다. 고객 고지서에는 청구에 쓰일 수 있는 보증금액이 적힙니다.

- 적용: all registered contractors · 삽입 위치: 보험 절 + 고지서
- 검사: check policy certificates and bond amount in notice
- 위반 시: 보증 한도 초과 손해는 소비자 부담(고지서 명시)
- 주의: RCW 18.27.040·070 조문 자체는 이 세션에서 개별 확인하지 못해 unverified입니다.

## `WA-RCW-6004-LIEN` — 유치권·유보금 · `unverified`

**근거:** RCW 60.04.021 (lien), 60.04.031 (notice), 60.04.071  
**출처:** https://app.leg.wa.gov/RCW/default.aspx?cite=60.04.021

**요건(EN):** A lien claimant must give the owner a pre-claim notice within the statutory window; the L&I customer notice recommends written lien releases and a retainage hold.

**요건(KO):** 유치권 청구권자는 법정 기간 안에 소유자에게 사전 통지를 해야 합니다. L&I 고지서는 서면 유치권 말소서와 유보금 유지를 권장합니다.

- 적용: all private works · 삽입 위치: 유치권 절
- 검사: check lien-release condition per payment
- 위반 시: 통지 흠결 시 유치권 무효
- 주의: RCW 60.04 조문은 이 세션에서 개별 확인하지 못해 unverified입니다. 등록 시공사 요건은 verified입니다.
