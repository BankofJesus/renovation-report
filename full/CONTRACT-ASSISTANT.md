# CONTRACT-ASSISTANT — 계약서 작성·리뷰 모듈 스펙

> 상태 v1 · 2026-12-11 · Lead 작성 (app-architect 설계 팩의 계약 파트 확장)
> 상위: `PRD-ko.md` §6.8 FR-42~51 · `RFQ-AND-CONTRACTOR.md` §5(상태머신) · `research/contract-assistant/`(조항·규칙 데이터)
> 목표: **소비자가 계약서를 "읽고 서명"하게 만든다.** AI는 대신 결정하지 않고, 번역·발견·문구화·추적을 맡는다.

---

## 0. 두 개의 진입 경로

| 모드 | 입력 | 출력 | 서명 |
|---|---|---|---|
| **Draft (작성)** | 낙찰된 QuoteVersion + RFQ | 범위표(Exhibit A/C) → 평이화 문장 → 조항 세트 → 준비도 점수 | 심각 0이면 가능 |
| **Review (리뷰)** | 시공사가 보낸 PDF/사진 | 조항 분절 → 원문 인용 → 위험 등급 → 대안 문구 → 수정 요청서 | 심각 0 + 재대조 통과 전 차단 |

두 모드는 같은 `ContractDraft`/`Finding`/`ClauseRef` 모델을 공유한다. 리뷰 결과는 초안에 병합될 수 있다.

## 1. 처리 파이프라인 (R0~R6)

```
R0 수신      PDF/이미지, 20MB, 90일 보관, 해시 기록
R1 OCR       페이지→텍스트, 표·부속서는 구조 보존(JSON), 신뢰도 페이지별
R2 분절       조항 경계(번호·제목·문단), 부속서는 ScopeItem으로 매핑
R3 분류       ClauseRef 매칭(라이브러리 14종) + 미분류 표시
R4 범위 대조  계약 범위 vs QuoteVersion 라인 diff (누락/추가/모호 allowance)
R5 위험 판정  규칙 20종 → Finding(severity, citation, rationale, counter_language)
R6 산출       준비도 점수, 수정 요청서(영/한), 협상 질문, 서명 게이트
```

- R1 실패(스캔 품질) 시 페이지 재촬영 요청. OCR 신뢰도 < 0.85 페이지는 "원문 확인 필요" 배지.
- 모든 Finding은 **원문 인용 문자열 + 페이지/조항 번호**를 필수로 갖는다(환각 방지).
- 조항 매칭은 `clause_id` 또는 `unclassified`. 미분류는 경고 목록에만 넣고 위험 판정은 하지 않는다.

## 2. 데이터 계약

`research/contract-assistant/clauses.json` / `redflags.json` 소비. 핵심 레코드:

```ts
interface Finding {
  finding_id: string;
  clause_ref: string | null;        // 라이브러리 조항
  source_quote: string;             // 원문 인용 (필수)
  page: number; clause_no: string | null;
  severity: 'critical'|'major'|'minor';
  rule_id: string;                  // redflags.json
  rationale_en: string; rationale_ko: string;
  counter_language_en?: string;     // 대안 문구
  questions: string[];              // 협상 질문(영/한)
  state_ref?: { state: string; citation_url: string; summary_ko: string };
  status: 'open'|'accepted'|'resolved'|'waived';
}
interface ReadinessScore { total: 0..100; by_severity: {critical:number;major:number;minor:number}; deductions: {rule_id:string; points:number}[] }
```

점수식: `100 − Σ(가중치)`, 가중치 critical 25 / major 8 / minor 2, 하한 0. **critical 1건 = 서명 차단**(점수와 무관).

## 3. 안전 규칙 (리뷰 오판 최소화)

1. 원문 인용 없는 Finding은 UI에 표시하지 않는다.
2. critical은 **누락·불리·법정 필수 위반**만. 해석 차이는 major.
3. 대안 문구는 "제안" 라벨, 원문 diff를 함께 보여준다(덮어쓰기 금지).
4. 주(state) 필수 조항은 1차 출처 URL이 있을 때만 critical로 승격.
5. AI 신뢰도 < 0.6 finding은 "확인 권장" 접기 그룹.
6. "AI 리뷰는 정보 제공, 법률 자문 아님" 상시. $150k+ 또는 분쟁 이력 시 변호사 배너.
7. 사용자가 Finding을 `waived` 처리하면 사유 1줄을 남긴다.

## 4. 화면 상태

`UPLOAD → PARSING → REVIEW(목록/상세) → COUNTER_LETTER → REVISION_WAIT → RECHECK → SIGN_READY`

- `PARSING` 실패: 페이지 재촬영/직접 붙여넣기 대안.
- `SIGN_READY` 조건: critical 0, major는 accepted 또는 waived(사유 필수), 수정본이면 재대조 완료.
- 시공사 포털: 수정 요청서 수신 → 수정본 업로드 → 양측 diff 확인.

## 5. API

| 메서드 | 경로 | 비고 |
|---|---|---|
| POST | `/contracts/{id}/source` | 업로드, 해시 반환 |
| GET | `/contracts/{id}/parse` | 조항/신뢰도/부속서 |
| POST | `/contracts/{id}/review` | R3~R6 실행(비동기 job) |
| GET | `/contracts/{id}/findings?severity=` | 인용 포함 |
| PATCH | `/findings/{id}` | accepted/waived(+사유) |
| GET | `/contracts/{id}/counter-letter?lang=en\|ko` | 초안 |
| POST | `/contracts/{id}/revisions` | 수정본 재대조 |
| GET | `/contracts/{id}/diff?a=&b=` | 버전 대조 |
| POST | `/contracts/{id}/sign` | critical 0 검증, ESIGN 고지 |
| GET | `/clauses` · `/clauses/{id}` | 라이브러리(영/한) |

## 6. 평가

- 골든셋: 실제 익명 계약서 10건 + 합성 20건(위험 주입). 지표: critical recall ≥ 0.9, 오탐률 ≤ 10%, 인용 정확도 100%.
- 읽기 난이도: 평이화 출력 FK ≤ 8.5, 문장 ≤ 20단어.
- 회귀: 규칙 변경 시 스냅샷 diff 리뷰.

## 7. 수용 테스트 (ID)

`CT-01` 업로드→파싱, `CT-02` 스캔 저품질 재요청, `CT-03` critical 검출 시 서명 차단, `CT-04` 수정본 재대조 후 해제, `CT-05` 인용 없는 finding 미노출, `CT-06` 주 필수 조항 삽입, `CT-07` UPL 고지 노출, `CT-08` waived 사유 필수, `CT-09` ESIGN 동의 기록, `CT-10` 90일 삭제.

## 8. 열린 결정

- OCR 엔진(자체 vs 상용) — v1은 어댑터 + 수동 붙여넣기 폴백.
- 수정 요청서 전송 채널(이메일 vs 포털 알림).
- 변호사 에스컬레이션 파트너(주별).
- 계약서 언어가 영어가 아닌 경우(스페인어·한국어 원문) 처리 우선순위.
