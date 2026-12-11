# Risk scan rules (23) and readiness score

> Data file: `redflags.json`. Not legal advice.

## Readiness score
Deterministic, additive, monotonic. A fix always raises or holds the score; a new defect always lowers it.
```text
score = max(0, 100 - (12 * critical_open + 5 * major_open + 2 * minor_open) - 3 * max(0, 14 - present_clauses))
if critical_open > 0: score = min(score, 64)
```
- Weights: critical 12, major 5, minor 2.
- Coverage penalty: 3 points for each of the first 14 required clauses absent, capped at 42.
- Critical gate: any open critical rule caps the score at 64, so a critical miss can never read as ready.
- Bands: 85-100 ready with notes · 65-84 sign only after fixes · 40-64 needs rework · 0-39 do not sign yet.
- The score is a triage signal, not a prediction of disputes. Report it with the open rule list, never alone.

## Rule table

| id | severity | detector | clause |
|---|---|---|---|
| `missing-scope-schedule` | **critical** | missing_clause | `scope-of-work-and-deliverables` |
| `scope-under-200-chars` | **major** | text_length | `scope-of-work-and-deliverables` |
| `no-exclusions` | **major** | missing_clause | `exclusions-and-owner-supplied-items` |
| `deposit-over-20pct` | **critical** | numeric_threshold | `deposit-cap` |
| `missing-deposit-cap` | **critical** | missing_clause | `deposit-cap` |
| `payment-no-milestones` | **critical** | missing_clause | `contract-price-and-payment-schedule` |
| `price-not-fixed` | **critical** | phrase_pattern | `contract-price-and-payment-schedule` |
| `change-order-verbal` | **critical** | phrase_pattern | `change-order-procedure` |
| `no-change-order-form` | **major** | missing_clause | `change-order-unit-prices` |
| `no-completion-date` | **critical** | missing_clause | `schedule-and-start-date` |
| `no-liquidated-damages` | **major** | missing_clause | `delay-and-liquidated-damages` |
| `owner-pulls-permits` | **critical** | phrase_pattern | `permit-and-licence-responsibility` |
| `no-licence-number` | **critical** | regex_absent | `permit-and-licence-responsibility` |
| `no-lien-waiver-clause` | **critical** | missing_clause | `lien-waivers-and-releases` |
| `unconditional-waiver-only` | **critical** | phrase_pattern | `lien-waivers-and-releases` |
| `no-insurance` | **critical** | missing_clause | `insurance-and-bond` |
| `no-cancellation-notice` | **critical** | missing_clause | `termination-and-right-to-cancel` |
| `one-sided-termination` | **major** | missing_clause | `termination-and-right-to-cancel` |
| `arbitration-fee-shift` | **major** | phrase_pattern | `dispute-resolution` |
| `allowance-no-cap` | **major** | regex_absent | `materials-and-allowances` |
| `vague-word-present` | **minor** | phrase_pattern | `scope-of-work-and-deliverables` |
| `pay-when-paid` | **major** | phrase_pattern | `contract-price-and-payment-schedule` |
| `final-payment-before-punchlist` | **major** | missing_clause | `final-completion-and-warranty-transfer` |


---

## `missing-scope-schedule` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "scope-of-work-and-deliverables"}`

**EN finding** — The contract has no itemised scope schedule. A one-line description lets the contractor decide what is included.

**KO finding** — 계약서에 항목별 공사 범위표(별첨 A)가 없습니다. 한 줄 설명만 있으면 무엇이 포함되는지 시공사가 정합니다.

**Fix (EN)** — Attach Schedule A: room, item, brand, model, finish, quantity, and initial each page.

**Fix (KO)** — 별첨 A를 붙이세요: 공간·항목·브랜드·모델·마감·수량을 적고 모든 페이지에 서명하세요.

**Ask (EN)** — Can we turn the scope into a room-by-room priced schedule before signing?

**Ask (KO)** — 서명 전에 공사 범위를 공간별 가격표로 바꿀 수 있나요?

**Clause:** `scope-of-work-and-deliverables` · **State refs:** `CA-BPC-7159-WRITTEN-SCOPE`


---

## `scope-under-200-chars` — major · weight 5

**Detector** `{"type": "text_length", "clause_id": "scope-of-work-and-deliverables", "max_chars": 200}`

**EN finding** — The scope description is under 200 characters. Short scope text cannot support a fixed price.

**KO finding** — 공사 범위 설명이 200자 미만입니다. 짧은 범위 문구로는 고정 가격을 뒷받침할 수 없습니다.

**Fix (EN)** — Expand the scope to at least one line per room and per trade.

**Fix (KO)** — 범위를 공간별·공종별로 각각 한 줄 이상 적으세요.

**Ask (EN)** — Which tasks sit inside this sentence, and which sit outside it?

**Ask (KO)** — 이 문장 안에 들어가는 일과 밖에 있는 일은 각각 무엇인가요?

**Clause:** `scope-of-work-and-deliverables`


---

## `no-exclusions` — major · weight 5

**Detector** `{"type": "missing_clause", "clause_id": "exclusions-and-owner-supplied-items"}`

**EN finding** — The contract never states exclusions. Everything left out becomes a priced change order.

**KO finding** — 계약서에 제외 범위가 없습니다. 빠진 일은 모두 유료 변경 공사가 됩니다.

**Fix (EN)** — Add Schedule B listing excluded work and owner-supplied items.

**Fix (KO)** — 별첨 B를 붙여 제외 공사와 소유자 지급 품목을 적으세요.

**Ask (EN)** — Is demolition, hauling, paint, and trim included or excluded?

**Ask (KO)** — 철거·반출·도장·몰딩은 포함인가요, 제외인가요?

**Clause:** `exclusions-and-owner-supplied-items`


---

## `deposit-over-20pct` — critical · weight 12

**Detector** `{"type": "numeric_threshold", "clause_id": "deposit-cap", "metric": "deposit_pct", "op": "gt", "value": 20}`

**EN finding** — The deposit is above 20 percent of the price. Loss risk sits on the owner before work starts.

**KO finding** — 선금이 계약가의 20퍼센트를 넘습니다. 공사 전 손실 위험이 소유자에게 있습니다.

**Fix (EN)** — Negotiate the deposit down to 10 percent, or to the state cap where one exists.

**Fix (KO)** — 선금을 10퍼센트로 낮추거나, 상한이 있는 주에서는 그 상한까지 낮추세요.

**Ask (EN)** — What does the deposit pay for on day one, and can it drop to 10 percent?

**Ask (KO)** — 선금은 첫날 무엇에 쓰이나요? 10퍼센트로 낮출 수 있나요?

**Clause:** `deposit-cap` · **State refs:** `CA-BPC-7159-DEPOSIT-CAP`


---

## `missing-deposit-cap` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "deposit-cap"}`

**EN finding** — No deposit clause. Nothing caps what the contractor may demand at signing.

**KO finding** — 선금 조항이 없습니다. 서명할 때 요구할 수 있는 금액에 상한이 없습니다.

**Fix (EN)** — Insert a deposit line with a percentage and a dollar cap.

**Fix (KO)** — 선금 항목에 비율과 달러 상한을 함께 적어 넣으세요.

**Ask (EN)** — How much deposit do you need, and what is it spent on?

**Ask (KO)** — 선금이 얼마나 필요하고, 어디에 쓰이나요?

**Clause:** `deposit-cap` · **State refs:** `CA-BPC-7159-DEPOSIT-CAP`


---

## `payment-no-milestones` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "contract-price-and-payment-schedule"}`

**EN finding** — No payment schedule tied to finished work. The owner may pay for work not yet done.

**KO finding** — 완료된 공사에 연동된 지급 일정이 없습니다. 아직 안 한 공사에 돈을 낼 수 있습니다.

**Fix (EN)** — Build a schedule of payments where each line names the work that must finish first.

**Fix (KO)** — 각 회차마다 먼저 끝나야 하는 공사를 적은 지급 일정을 만드세요.

**Ask (EN)** — What work must be finished before each payment?

**Ask (KO)** — 각 지급 전에 어떤 공사가 끝나야 하나요?

**Clause:** `contract-price-and-payment-schedule` · **State refs:** `CA-BPC-7159-PRICE-SCHEDULE`, `NY-GBL-771-PROGRESS-PAYMENTS`


---

## `price-not-fixed` — critical · weight 12

**Detector** `{"type": "phrase_pattern", "clause_id": "contract-price-and-payment-schedule", "patterns": ["estimate only", "approximate price", "price subject to", "plus materials", "cost plus"]}`

**EN finding** — The price is not a fixed contract price. The final bill can move without a change order.

**KO finding** — 가격이 고정 계약가가 아닙니다. 변경주문서 없이도 최종 청구액이 움직일 수 있습니다.

**Fix (EN)** — State a fixed total in dollars and cents, and name the only items that may change it.

**Fix (KO)** — 총액을 달러와 센트로 고정하고, 금액을 바꿀 수 있는 항목만 따로 적으세요.

**Ask (EN)** — Is this total fixed, and what exactly can move it?

**Ask (KO)** — 이 총액이 고정인가요? 그렇다면 무엇이 이 금액을 바꿀 수 있나요?

**Clause:** `contract-price-and-payment-schedule`


---

## `change-order-verbal` — critical · weight 12

**Detector** `{"type": "phrase_pattern", "clause_id": "change-order-procedure", "patterns": ["verbal change", "oral change", "in the field", "as directed by the contractor", "to be determined later"]}`

**EN finding** — The contract allows verbal or field-directed changes. Unwritten changes are hard to prove.

**KO finding** — 계약서가 구두 변경이나 현장 지시 변경을 허용합니다. 서면이 없는 변경은 입증이 어렵습니다.

**Fix (EN)** — Require a signed written change order before any changed work starts.

**Fix (KO)** — 변경 공사를 시작하기 전에 서면 변경주문서 서명을 받도록 하세요.

**Ask (EN)** — Do you start a change before I sign the change order?

**Ask (KO)** — 제가 변경주문서에 서명하기 전에 공사를 시작하시나요?

**Clause:** `change-order-procedure` · **State refs:** `CA-BPC-7159-CHANGE-ORDER`


---

## `no-change-order-form` — major · weight 5

**Detector** `{"type": "missing_clause", "clause_id": "change-order-unit-prices"}`

**EN finding** — No unit price list for extra work. Every small change needs a fresh negotiation.

**KO finding** — 추가 공사 단가표가 없습니다. 작은 변경마다 새로 협상해야 합니다.

**Fix (EN)** — Attach a unit price sheet with labour and material included.

**Fix (KO)** — 인건비와 자재비가 포함된 단가표를 첨부하세요.

**Ask (EN)** — What is your rate for drywall, tile, and an added outlet?

**Ask (KO)** — 석고보드, 타일, 콘센트 추가의 단가가 각각 얼마인가요?

**Clause:** `change-order-unit-prices`


---

## `no-completion-date` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "schedule-and-start-date"}`

**EN finding** — No completion date and no definition of substantial completion.

**KO finding** — 완공일과 실질 완공의 정의가 없습니다.

**Fix (EN)** — Insert both a start date and a completion date, and define substantial completion.

**Fix (KO)** — 착공일과 완공일을 적고, 실질 완공을 정의하세요.

**Ask (EN)** — What is the completion date, and what counts as complete?

**Ask (KO)** — 완공일이 언제이고, 어느 상태를 완공으로 보나요?

**Clause:** `schedule-and-start-date` · **State refs:** `CA-BPC-7159-START-COMPLETION`, `NY-GBL-771-DATES`


---

## `no-liquidated-damages` — major · weight 5

**Detector** `{"type": "missing_clause", "clause_id": "delay-and-liquidated-damages"}`

**EN finding** — No late-completion credit. The completion date carries no cost for the contractor.

**KO finding** — 지연 지체상금이 없습니다. 완공일을 어겨도 시공사에 비용이 생기지 않습니다.

**Fix (EN)** — Add a per-day credit with a cap and a short list of excused delays.

**Fix (KO)** — 하루당 지체상금과 상한, 면제 사유 목록을 넣으세요.

**Ask (EN)** — What per-day credit applies if the job runs late?

**Ask (KO)** — 공사가 늦어지면 하루당 얼마를 깎나요?

**Clause:** `delay-and-liquidated-damages`


---

## `owner-pulls-permits` — critical · weight 12

**Detector** `{"type": "phrase_pattern", "clause_id": "permit-and-licence-responsibility", "patterns": ["owner shall obtain all permits", "owner is responsible for permits", "permits by owner", "owner shall secure permits"]}`

**EN finding** — The owner is named as the permit holder. The owner becomes the owner-builder of record.

**KO finding** — 허가 명의가 소유자로 되어 있습니다. 소유자가 기록상 건축주가 됩니다.

**Fix (EN)** — Move permit duty and permit fees to the contractor unless the owner wants owner-builder status.

**Fix (KO)** — 소유자가 건축주 신분을 원하는 경우가 아니면 허가 의무와 수수료를 시공사로 옮기세요.

**Ask (EN)** — Will the permit sit in your name and will you pay the fees?

**Ask (KO)** — 허가를 시공사 이름으로 받고 수수료도 내시나요?

**Clause:** `permit-and-licence-responsibility` · **State refs:** `FL-489-103-OWNER-BUILDER`, `CA-BPC-7159-LICENSE-NUMBER`, `WA-RCW-1827-REGISTRATION`


---

## `no-licence-number` — critical · weight 12

**Detector** `{"type": "regex_absent", "clause_id": "permit-and-licence-responsibility", "patterns": ["licen[cs]e\\s*(no\\.?|number|#)\\s*[:#]?\\s*[A-Z0-9-]{4,}"]}`

**EN finding** — No licence or registration number on the contract. The owner cannot check standing.

**KO finding** — 계약서에 면허·등록 번호가 없습니다. 소유자가 정상 면허인지 조회할 수 없습니다.

**Fix (EN)** — Print the licence number and classification next to the contractor's legal name.

**Fix (KO)** — 시공사 법인명 옆에 면허 번호와 면허 종류를 인쇄하세요.

**Ask (EN)** — What is your licence number and classification?

**Ask (KO)** — 면허 번호와 면허 종류가 어떻게 되나요?

**Clause:** `permit-and-licence-responsibility` · **State refs:** `CA-BPC-7159-LICENSE-NUMBER`, `NY-GBL-771-LICENSE`, `WA-RCW-1827-REGISTRATION`


---

## `no-lien-waiver-clause` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "lien-waivers-and-releases"}`

**EN finding** — No lien waiver mechanism. Subcontractors can lien the house after the owner has paid.

**KO finding** — 유치권 포기서 장치가 없습니다. 소유자가 다 갚아도 하도급이 집에 유치권을 걸 수 있습니다.

**Fix (EN)** — Condition each payment on a signed conditional waiver, and require a final unconditional waiver plus bills-paid affidavit.

**Fix (KO)** — 회차 지급마다 조건부 포기서를 조건으로 걸고, 잔금 때 무조건부 최종 포기서와 미지급금 없음 확인서를 받으세요.

**Ask (EN)** — Will you give a conditional waiver with every payment?

**Ask (KO)** — 회차 지급마다 조건부 포기서를 주시겠어요?

**Clause:** `lien-waivers-and-releases` · **State refs:** `CA-CIV-8132-CONDITIONAL-WAIVER`, `TX-PROP-53-284-WAIVER`, `WA-RCW-6004-LIEN`


---

## `unconditional-waiver-only` — critical · weight 12

**Detector** `{"type": "phrase_pattern", "clause_id": "lien-waivers-and-releases", "patterns": ["unconditional waiver", "waives all liens", "final waiver upon request"]}`

**EN finding** — Only unconditional waivers appear. A waiver signed before payment clears kills lien rights.

**KO finding** — 무조건부 포기서만 있습니다. 지급 완료 전에 서명한 포기서는 유치권을 소멸시킵니다.

**Fix (EN)** — Use the statutory conditional waiver form for progress payments.

**Fix (KO)** — 회차 지급에는 법정 조건부 포기서 서식을 쓰세요.

**Ask (EN)** — Is the progress waiver conditional on the cheque clearing?

**Ask (KO)** — 회차 포기서는 수표 결제 완료를 조건으로 하나요?

**Clause:** `lien-waivers-and-releases` · **State refs:** `CA-CIV-8132-CONDITIONAL-WAIVER`, `TX-PROP-53-284-WAIVER`


---

## `no-insurance` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "insurance-and-bond"}`

**EN finding** — No liability or workers compensation requirement. Accident loss lands on the owner.

**KO finding** — 배상책임·산재보험 요건이 없습니다. 사고 손해가 소유자에게 옵니다.

**Fix (EN)** — Require liability certificates naming the owner as additional insured, plus workers compensation.

**Fix (KO)** — 소유자를 추가 피보험자로 한 배상책임 증서와 산재보험을 요구하세요.

**Ask (EN)** — Can I have your insurance certificates before day one?

**Ask (KO)** — 첫날 전에 보험 증서를 받을 수 있나요?

**Clause:** `insurance-and-bond` · **State refs:** `WA-RCW-1827-BOND-INSURANCE`, `CA-BPC-7159-CGL-NOTICE`


---

## `no-cancellation-notice` — critical · weight 12

**Detector** `{"type": "missing_clause", "clause_id": "termination-and-right-to-cancel"}`

**EN finding** — No right-to-cancel notice. The owner loses the cooling-off window in cancel-right states.

**KO finding** — 철회권 고지가 없습니다. 철회권이 있는 주에서 숙려 기간을 잃습니다.

**Fix (EN)** — Attach the statutory cancellation notice with a detachable form and a signature line.

**Fix (KO)** — 법정 철회 고지서와 분리 가능한 해지 양식, 서명란을 첨부하세요.

**Ask (EN)** — Where is the three-day cancellation notice in this contract?

**Ask (KO)** — 3일 철회권 고지는 계약서 어디에 있나요?

**Clause:** `termination-and-right-to-cancel` · **State refs:** `CA-BPC-7159-CANCEL-3DAY`, `NY-GBL-771-CANCEL-3DAY`


---

## `one-sided-termination` — major · weight 5

**Detector** `{"type": "missing_clause", "clause_id": "termination-and-right-to-cancel"}`

**EN finding** — Only the contractor may terminate. The owner cannot exit a failing job.

**KO finding** — 시공사만 해지할 수 있습니다. 소유자는 잘못된 공사에서 빠져나올 수 없습니다.

**Fix (EN)** — Add owner termination for cause after written notice and a cure period.

**Fix (KO)** — 서면 통지와 시정 기간 뒤 소유자가 사유 해지할 수 있게 하세요.

**Ask (EN)** — How can I end the contract if the work stalls?

**Ask (KO)** — 공사가 멈추면 계약을 어떻게 끝낼 수 있나요?

**Clause:** `termination-and-right-to-cancel`


---

## `arbitration-fee-shift` — major · weight 5

**Detector** `{"type": "phrase_pattern", "clause_id": "dispute-resolution", "patterns": ["owner shall pay all arbitration", "arbitration fees shall be borne by owner", "sole cost of the owner"]}`

**EN finding** — The owner bears all arbitration cost. Small claims become uneconomic to pursue.

**KO finding** — 중재 비용을 소유자가 모두 부담합니다. 작은 청구는 진행할수록 손해입니다.

**Fix (EN)** — Split the filing fee or let the contractor advance it, and keep small-claims court.

**Fix (KO)** — 신청료를 나누거나 시공사가 선납하게 하고, 소액재판권은 유지하세요.

**Ask (EN)** — Who pays the arbitration filing fee?

**Ask (KO)** — 중재 신청료는 누가 내나요?

**Clause:** `dispute-resolution`


---

## `allowance-no-cap` — major · weight 5

**Detector** `{"type": "regex_absent", "clause_id": "materials-and-allowances", "patterns": ["allowance\\s*(of|:)?\\s*\\$\\s?[0-9,]+"]}`

**EN finding** — Allowances carry no dollar figure. Finish selections become open-ended charges.

**KO finding** — 예산 허용액에 금액이 없습니다. 마감재 선택이 무제한 청구가 됩니다.

**Fix (EN)** — Put a dollar cap and a brand on every allowance, and return unused money to the owner.

**Fix (KO)** — 모든 예산 허용액에 금액 상한과 브랜드를 적고, 남은 돈은 소유자에게 돌려주게 하세요.

**Ask (EN)** — What dollar cap applies to the tile allowance?

**Ask (KO)** — 타일 예산 상한이 얼마인가요?

**Clause:** `materials-and-allowances`


---

## `vague-word-present` — minor · weight 2

**Detector** `{"type": "phrase_pattern", "clause_id": "scope-of-work-and-deliverables", "patterns": ["as needed", "as required", "and/or", "TBD", "to be determined", "reasonable", "approximately", "miscellaneous", "and so on"]}`

**EN finding** — Vague words stand in for a number or a list. Each one hides a later argument.

**KO finding** — 모호한 표현이 숫자나 목록 자리에 있습니다. 하나하나가 나중의 분쟁이 됩니다.

**Fix (EN)** — Replace each vague phrase with a quantity, a range, or a named product.

**Fix (KO)** — 모호한 표현을 수량, 범위, 또는 제품명으로 바꾸세요.

**Ask (EN)** — Which items do 'as needed' and 'miscellaneous' cover here?

**Ask (KO)** — 여기서 '필요시'와 '기타'는 어떤 항목을 말하나요?

**Clause:** `scope-of-work-and-deliverables`


---

## `pay-when-paid` — major · weight 5

**Detector** `{"type": "phrase_pattern", "clause_id": "contract-price-and-payment-schedule", "patterns": ["pay when paid", "pay if paid", "when owner is paid", "after lender disburses"]}`

**EN finding** — Payment is tied to a third party's money. The owner may wait for the lender.

**KO finding** — 지급이 제3자의 자금에 연동됩니다. 대출 기관 지급까지 기다릴 수 있습니다.

**Fix (EN)** — Add a backstop date, such as 10 days after lender disbursement.

**Fix (KO)** — 대출 지급 후 10일처럼 최종 지급 기한을 함께 넣으세요.

**Ask (EN)** — If the lender is slow, when do you still expect payment?

**Ask (KO)** — 대출 실행이 늦어지면 언제까지 지급을 기대하시나요?

**Clause:** `contract-price-and-payment-schedule`


---

## `final-payment-before-punchlist` — major · weight 5

**Detector** `{"type": "missing_clause", "clause_id": "final-completion-and-warranty-transfer"}`

**EN finding** — Final payment falls due before a cleared punch list. Repair leverage disappears.

**KO finding** — 하자 목록 정리 전에 잔금이 지급됩니다. 보수 요구 수단이 사라집니다.

**Fix (EN)** — Hold at least 5 percent until the punch list is cleared and documents are handed over.

**Fix (KO)** — 하자 목록 정리와 서류 인계 전까지 최소 5퍼센트를 유보하세요.

**Ask (EN)** — How much do you hold back until the punch list is done?

**Ask (KO)** — 하자 목록이 끝날 때까지 얼마를 유보하나요?

**Clause:** `final-completion-and-warranty-transfer` · **State refs:** `CA-CIV-8132-CONDITIONAL-WAIVER`
