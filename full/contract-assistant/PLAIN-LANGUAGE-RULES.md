# Plain-language rules — rewrite engine spec

> Applies to (a) scope-to-contract rewriting, (b) the EN clause bank, (c) the Korean layer.
> Not legal advice — see `README.md` for the UPL guard.

## 1. Readability contract

Every generated sentence must pass all six checks before it reaches the user.

| # | Rule | Hard limit | Test |
|---|---|---|---|
| R1 | Flesch-Kincaid grade | ≤ 8.0 | `textstat.flesch_kincaid_grade` on each paragraph |
| R2 | Sentence length | ≤ 20 words (EN), ≤ 45 어절 (KO) | split on `. ! ?` and `다.` |
| R3 | Voice | active ≥ 90% of sentences | flag `be + past participle` |
| R4 | One idea per sentence | 1 clause set | flag two `and`/`but` joins in one sentence |
| R5 | No vague filler | 0 hits | banned list in §3 |
| R6 | Concrete anchor | every scope line names quantity, size, brand, or model | regex per line |

A paragraph that fails R1 or R5 twice goes back to the rewriter. A clause that cannot pass R1 without losing a legal term keeps the term and adds a parenthetical gloss.

## 2. Jargon → consumer sentence table (34 pairs)

Rewrite left into right. Keep the legal term in the contract body only when the statute names it; otherwise use the right column alone.

| Jargon | Consumer rewrite (EN) | 소비자 문장 (KO) |
|---|---|---|
| substantial completion | the point when the work is usable for its purpose, except for small listed items | 작은 하자 목록만 남고 실제로 쓸 수 있게 된 상태 |
| retainage | money the owner holds back until the job is done | 일이 끝날 때까지 떼어 두는 돈 |
| mechanic's lien | a claim on the house filed by someone who was not paid | 일하고 돈을 못 받은 사람이 집에 거는 담보 청구 |
| lien waiver | a paper saying the worker gives up the right to file a lien | 유치권을 걸지 않겠다는 서류 |
| conditional waiver | the waiver only counts once the cheque clears | 돈이 실제로 들어와야 효력이 생기는 포기서 |
| unconditional waiver | the waiver counts even before the money arrives | 돈을 받기 전에도 효력이 생기는 포기서 |
| preliminary notice | a letter saying the sender may file a lien later | 나중에 유치권을 걸 수 있다고 미리 보내는 편지 |
| notice of commencement | the paper the owner records before work starts | 공사 전에 시청에 등록하는 착공 신고서 |
| change order | a signed paper that changes the work or the price | 공사나 금액을 바꾸는 서명 문서 |
| allowance | a set dollar amount for a material the owner picks later | 나중에 고를 자재에 미리 정해 둔 금액 |
| fixed price | one total price that only a change order can move | 변경주문서로만 바뀌는 고정 총액 |
| cost plus | the contractor's cost plus an agreed markup | 실제 원가에 정한 마진을 더한 방식 |
| time and materials | you pay for hours worked and materials bought | 일한 시간과 산 자재만큼 내는 방식 |
| liquidated damages | a set amount the contractor credits you for each late day | 늦은 날마다 시공사가 깎아 주는 정해진 금액 |
| punch list | the list of small unfinished items before final payment | 잔금 전에 남은 자잘한 마감 항목 목록 |
| concealed condition | damage or code work found after opening a wall | 벽을 열어야 알 수 있는 손상이나 법규 보수 |
| code compliant | built to the rules the city enforces | 시가 강제하는 기준대로 지은 상태 |
| permit pull | apply for and receive the permit | 허가를 신청해서 받는 일 |
| as-built drawings | drawings showing what was actually built | 실제로 지은 대로 고친 도면 |
| scope creep | work that quietly grows past the contract | 계약 범위를 슬그머니 넘는 일 |
| back charge | money the owner deducts for a fix the contractor owed | 시공사가 고쳐야 할 일을 소유자가 대신 하고 빼는 돈 |
| jointly and severally | each party can be made to pay the whole amount | 어느 한쪽에 전액을 청구할 수 있는 책임 |
| indemnify | cover the other side's loss | 상대의 손해를 대신 물어주는 것 |
| hold harmless | do not pursue the other side for a covered loss | 이미 보상된 손해로 상대를 추궁하지 않는 것 |
| addendum | a written addition to the contract | 계약에 덧붙이는 서면 |
| invoice | the bill asking for money | 돈을 달라는 청구서 |
| draw | one lender release of construction money | 대출금을 한 번에 푸는 회차 |
| escrow | a third party holds the money | 제3자가 맡아 두는 돈 |
| amortize | spread a cost over several payments | 비용을 여러 회차로 나눠 내는 것 |
| builder's risk | insurance on the building while it is under construction | 공사 중 건물에 드는 보험 |
| certificate of insurance | the paper proving insurance is active | 보험이 살아 있음을 보여 주는 증서 |
| performance bond | a bond that pays to finish the job if the contractor walks | 시공사가 그만두면 완공 비용을 대 주는 보증 |
| latent defect | a fault that shows up later | 나중에 드러나는 결함 |
| walk-through | a joint inspection at the end | 마무리 때 함께 도는 현장 확인 |

## 3. Banned words and repairs

| Banned | Why | Repair |
|---|---|---|
| as needed / as required | no quantity | name count, unit, or trigger |
| reasonable / reasonably | two people disagree later | put a number or a deadline |
| TBD / to be determined | no anchor | price, date, or named product |
| approximately / about | hides a range | give `X to Y` |
| and/or | ambiguous | pick one, or write both cases |
| miscellaneous / and so on | hides items | list up to five or say "no others" |
| standard / normal / proper | no benchmark | cite code, brand, or spec sheet |
| best / high quality | marketing | name the grade or model |
| from time to time | no schedule | give a frequency |
| satisfactory | whose opinion? | "passes the city inspection" |
| promptly / soon | no clock | business-day count |
| if necessary | no test | name the condition |

Exception: when a statute's own text uses the word, keep it and gloss it once in the "무슨 뜻" field.

## 4. Clause rewrite pipeline

1. **Extract** — pull scope rows from the BOQ: room, item, quantity, material, ref photo id.
2. **Expand** — one contract sentence per BOQ row, R2–R6 enforced.
3. **Anchor** — attach brand/model or a stated allowance range to every material row.
4. **Bound** — add start rule, finish rule, and a change-order hook to every scope block.
5. **Test** — run R1–R6; a failure returns to step 2 with the failing rule id.
6. **Korean pass** — translate from the EN sentence, not from the BOQ (see §5).
7. **Guard** — stamp the UPL and e-sign notes; block auto-signature without a human review step.

## 5. Korean layer style

- Target: 존댓말 consumer Korean, 해요체 아닌 **합니다체**. Short declaratives.
- Write what the homeowner must do or know, not a translation of the English syntax.
- Translate the concept, not the term: "conditional waiver" → "돈이 들어와야 효력이 생기는 포기서".
- Keep numbers in Arabic digits with units (`10퍼센트`, `3영업일`, `1,000달러`).
- Legal terms that appear in a Korean court or agency paper may stay in English once with a Korean gloss, e.g. "유치권 포기서(lien waiver)".
- Avoid: "~에 따라야 한다", "~할 수 있다" chains, "상당한", "적절한", "필요시", "추후".
- Sentence cap: 45 어절. One clause set per sentence.
- Field labels stay fixed so the UI is stable: `무슨 뜻` / `왜 중요` / `빠지면 생기는 일` / `시공사에게 물어볼 질문`.
- Never localise a statutory quote. Mark it `[법정 문구 — 원문 유지]` and show the English source.

## 6. Quality gates for reviewers

- Read the clause aloud. If you run out of breath, split it.
- Ask "could two people read this differently?" If yes, it fails.
- Ask "does it name a number, a date, a brand, or a document?" If none, it fails.
- Korean reads natural to a non-expert homeowner. Legalese residue is a defect.
- Every clause keeps exactly two contractor questions, both answerable in one sentence.
