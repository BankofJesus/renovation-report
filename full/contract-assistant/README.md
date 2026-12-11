# Contract assistant data pack (US homeowner app)

Consumer-language data pack that powers five surfaces of the renovation contract assistant:
**(a)** plain-language rewrite of a photo BOQ into contract wording, **(b)** bilingual EN/KO clause explainer,
**(c)** risk scan + readiness score, **(d)** negotiation question generator, **(e)** state-required clause insertion (CA/TX/FL/NY/WA).

| | |
|---|---|
| Version | 1.0 |
| Owner | contract-legal (task-5) |
| Locale | en-US + ko-KR |
| Status | content-complete; CA/TX/FL statutory text verified, some agency pages bot-blocked (see `STATE-CONTRACT-RULES.md` status column) |
| Not | a law firm, a legal opinion, a state-approved contract form |

---

## 1. ⚠️ Not legal advice — UPL guard

The app is not a law firm and the pack is not legal advice. Every surface that shows contract language must carry the note below, in the user's language, next to the signature and review buttons.

**EN (verbatim, ship this):**
> This assistant explains common contract terms and suggests wording. It is not legal advice and it does not create a lawyer-client relationship. Contract rules differ by state, city, and project. Have a licensed attorney review your contract before you sign if the price is high, the work is structural, or the deal is unusual.

**KO (verbatim, ship this):**
> 이 도우미는 계약 조항을 쉽게 설명하고 문구를 제안합니다. 법률 자문이 아니며 변호사-의뢰인 관계가 생기지 않습니다. 계약 규칙은 주·시·공사 종류마다 다릅니다. 금액이 크거나 구조 공사이거나 조건이 특이하면 서명 전에 변호사에게 검토를 받으세요.

UPL-safe behaviour rules:

1. **Never say "this contract is legal" or "this clause is required".** Say "many contracts in {state} include …" and link the statute. The only exception is a verbatim statutory form, which is labelled as a quote.
2. **Never fill a blank with a fact the app cannot verify** (licence status, permit status, bond amount). Render `[확인 필요]` and link the lookup.
3. **Never draft party-specific legal positions** (who is liable, who wins a dispute). Explain, do not conclude.
4. **Show the source next to every state rule** and repeat the disclaimer on the state insertion screen.
5. **Offer a hand-off**, not a substitute: "이 조항으로 진행하기 전에 변호사 검토를 권합니다."
6. **Do not call the output a "standard contract".** See §2.

## 2. ⚠️ "Not a state-approved standard form" note

Ship this wherever a generated contract is downloaded or signed:

> This is a generated draft built from a plain-language clause bank. It is **not** the state-approved or association-approved standard form. Cities and agencies publish their own forms; compare against the link for your state before signing.

### Official form and agency starting points

| State | Source |
|---|---|
| CA | CSLB consumer pages and licence lookup — https://www.cslb.ca.gov/ |
| CA | B&P § 7159 statutory text — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=7159 |
| TX | Texas Property Code ch. 53 — https://statutes.capitol.texas.gov/Docs/PR/htm/PR.53.htm |
| TX | TDLR (trade licensing, no statewide GC licence) — https://www.tdlr.texas.gov/ |
| FL | Fla. Stat. § 713.13 / § 713.015 — https://www.flsenate.gov/Laws/Statutes/2024/0713.13 |
| FL | DBPR contractor licence lookup — https://www.myfloridalicense.com/wl11.asp |
| NY | GBL art. 36-A § 771 — https://www.nysenate.gov/legislation/laws/GBS/771 |
| NY | NYC DCWP home improvement licence — https://www.nyc.gov/site/dca/businesses/license-checklist-contractor.page |
| WA | RCW 18.27.114 customer notice — https://app.leg.wa.gov/RCW/default.aspx?cite=18.27.114 |
| WA | L&I contractor registration lookup — https://fortress.wa.gov/lni/bbip/Search.aspx |
| Federal | HUD forms library — https://www.hud.gov/program_offices/administration/hudclips/forms |

HUD publishes no national renovation contract form; HUD forms matter for FHA 203(k) and lead-paint disclosure (40 CFR 745), not as a general contract template. Say so; do not imply a federal template exists.

## 3. ⚠️ ESIGN / UETA e-signature note

Ship this on the signature screen and in the signed-record receipt:

> You can sign electronically. The federal ESIGN Act (15 U.S.C. § 7001) and your state's UETA adoption give an electronic signature the same effect as ink, provided both sides consent and you can keep a copy. Consent is captured separately from the contract itself. You may withdraw consent and ask for paper. Keep the emailed copy — it is your record.

Rules for the signature flow:

1. **Separate consent step**, its own checkbox, not buried in "I agree to the terms".
2. **Disclose hardware/software needs** before consent (PDF viewer, email address).
3. **Deliver a complete copy** with all attachments to the email on file at signing.
4. **Record**: signer email, IP, UTC timestamp, document hash, consent text version.
5. **Withdrawal path** must be stated (email to a monitored address) and honoured before countersignature.
6. **Wet-ink exceptions**: notarised forms (FL NOC, TX homestead recording), lien waivers that a county requires in original, and anything a lender insists on paper. Flag these instead of e-signing.
7. **Korean layer**: offer the consent and the ESIGN notice in Korean too; the record copy keeps both languages.

## 4. Files

| File | What it is | Consumed by |
|---|---|---|
| `CLAUSES.md` | 19 clauses, EN + natural Korean, meaning/why/risk/questions/red flags | human review, content ops |
| `clauses.json` | same clause bank, stable ids, schema below | (a)(b)(d)(e) |
| `RED-FLAGS.md` | 23 scan rules, severities, score formula, fix text | (c)(d) |
| `redflags.json` | machine rules with detectors and weights | (c) risk engine |
| `STATE-CONTRACT-RULES.md` | CA/TX/FL/NY/WA rules, 1차 출처 URLs, status flags | (e) insertion engine |
| `state-contract-rules.json` | same rules, ids matched by `state_refs` | (e) |
| `PLAIN-LANGUAGE-RULES.md` | readability gates, 34-pair jargon table, banned words, KO style | (a)(b) rewriter |
| `README.md` | this file: guards, sources, integration, limits | app shell, QA |

### `clauses.json` schema

```json
{
  "meta": {"schema_version": "1.0", "locale": "en-US+ko-KR", "count": 19},
  "clauses": [{
    "id": "kebab-case-category-id",
    "category": "scope|payment|changes|schedule|permits|materials|warranty|liens|risk-transfer|termination|dispute|site|closeout",
    "title_en": "", "title_ko": "",
    "plain_en": "", "ko": "",
    "meaning": "", "why": "", "risk_if_missing": "",
    "questions": ["", ""],
    "red_flags": ["", ""],
    "state_refs": ["CA-BPC-7159-WRITTEN-SCOPE"],
    "severity_if_missing": "critical|major|minor"
  }]
}
```

`state_refs` are ids from `state-contract-rules.json`. Every ref must resolve; a dangling ref fails CI.

### Readiness score

Defined once, in `RED-FLAGS.md` §1 and `redflags.json.meta.scoring`. Summary: base 100, deduct 12/5/2 per open critical/major/minor rule, deduct 3 per missing required clause (cap 42), floor 0, and cap at 64 while any critical rule is open. Bands 85/65/40. Always print the score with the open-rule list; never print the number alone.

## 5. Integration order

1. BOQ photos → scope rows (`PLAIN-LANGUAGE-RULES.md` §4 steps 1–3).
2. Draft contract from `clauses.json`; mark unmatched rows as gaps.
3. State selector → inject rules from `state-contract-rules.json` where `applies_to` matches; quote statutory text verbatim.
4. Scan with `redflags.json` → score + findings + fix text.
5. Question generator → the two questions per finding, with answer capture fields:
   `{rule_id, asked_at, answer_text, answer_by, accepted, evidence_url}`.
6. Explain panel → `meaning` / `why` / `risk_if_missing` in the selected language.
7. Review gate → UPL note, not-a-standard-form note, ESIGN consent, then sign.

## 6. Known limits

- **Not verified in-session:** TX statewide licensing status, NYC DCWP licence details, WA RCW 60.04 lien text and RCW 18.27.040 bond text. Marked `unverified`; confirm before launch.
- **Local overlays not covered:** city permits, historic districts, HOA rules, coastal/rental regulation.
- **Detectors are heuristics.** `phrase_pattern` rules can misfire on well-drafted contracts. Never auto-block signing on a single minor hit.
- **No case-law layer.** The pack explains statutes, not appellate outcomes.
- **Korean layer is a consumer aid, not a certified translation.** If both languages are signed, state which one controls.
- **Scoring is triage.** A 92 means "no red flags found by 23 rules", not "safe".
- **Refresh cadence:** re-check every `verified` URL each quarter; statutes amend. Record the fetch date when re-verifying.

## 7. Acceptance self-check

| Criterion | Where |
|---|---|
| 14+ clauses, all EN + KO | `clauses.json` — 19 |
| 5 states with primary sources | `state-contract-rules.json` — 36 rules, 5 states, `unverified` flagged |
| 30+ jargon pairs | `PLAIN-LANGUAGE-RULES.md` — 34 |
| 20+ risk rules | `redflags.json` — 23 |
| Score formula | `RED-FLAGS.md` §1, machine copy in `meta.scoring` |
| UPL + ESIGN notes | this file §1, §3 |
| Both JSON files parse | `python3 -m json.tool` clean |
