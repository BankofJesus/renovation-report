# UX 패턴 카탈로그 — 채택 6 / 회피 6

> 실측 2026-12-13. 각 패턴에 URL·스크린샷·이유·이식 방법을 붙인다. 기계 판독용 사본: `patterns.json`.
> 표기: **[채택 A#]** = 우리 제품(사진→시안→견적)에 가져올 것, **[회피 B#]** = 피할 것.

---

## 채택 (Adopt)

### A1. 가치 확인 직후의 단일 게이트 — "저장"에서만 계정 요구
- **표면:** 사진 상세 라이트박스 → Save → 가입 모달
- **URL/샷:** `https://www.houzz.com/photos/armonk-residence-transitional-kitchen-new-york-phvw-vp~11897360` → `/signup` / `shots/08_save_login_gate.png`, `22_signup_page.png`
- **관찰:** 조회·필터·프로 열람은 전부 무로그인. 계정은 **저장이라는 되돌릴 수 없는 가치 행위**에서만 요구. 모달 카피는 "Sign up to unlock the full picture"로 저장을 "전체 그림 보기"로 번역. 가입 URL에 `u=<복귀URL>&s=viewSpace&t=201&m=41` — **의도·복귀경로·실험코드가 유실 없이 전달**된다.
- **이유:** 가입 전 이탈을 최소화하면서, 가입 직후 **하던 일로 정확히 복귀**시켜 첫 세션 성공률을 높인다. 계정 가치를 "저장한 내 시안"으로 정의하는 것과 동일.
- **이식:** 시안 저장/공유/견적 요청 3지점에만 게이트, URL에 `returnTo`+`intent` 파라미터. 게이트 카피는 "저장하면 견적까지 한 번에" 처럼 **다음 단계 가치**로.

### A2. AI 요약을 근거 원문과 동시 노출
- **표면:** 프로 프로필 "Profile Summary / Clients Like Most / Things to Know" + 바로 아래 리뷰 원문
- **URL/샷:** `https://www.houzz.com/professionals/interior-designers-and-decorators/soko-design-pfvwus-pf~1168091197` / `shots/15_pro_profile.png`
- **관찰:** AI 생성물에 "This summary was automatically generated from this pro's business description, projects, reviews, and credentials." 고지. 요약이 접히지 않고 상단에 고정. 리뷰 원문이 같은 화면에 있어 **역추적 검증**이 가능.
- **이유:** AI 요약의 최대 약점은 환각인데, 근거를 같은 화면에 두면 **환각 비용을 사용자가 즉시 확인**할 수 있다. 동시에 판단 시간을 줄여 문의 전환을 올린다.
- **이식:** 견적/시공사 요약, 상담 브리프 요약에 동일 구조(요약 카드 + 근거 원문 링크/앵커). "AI" 단어 대신 "자동 생성" 톤 유지.

### A3. 가이드 인테이크 — 선택형 칩 3단 후 연락처
- **표면:** 프로 문의 모달(`hz-contact-pro-modal--guided-intake`)
- **URL/샷:** 프로필의 Send Message / `shots/17_intake_step1.png`, `17b_intake_step2.png`, `17c_intake_step3.png`
- **관찰:** ①프로젝트 유형 ②착수 시기(As soon as possible~Just exploring) ③예산 구간(Under $25K~$150K+/Not sure) — **전부 Optional** — 마지막에 Name/Email/Phone/Zip/Message. "Save this message to reuse with other pros" 체크박스.
- **이유:** 타이핑 0으로 리드 품질(예산·시기)을 확보하고, 마지막에만 개인정보를 요구해 **폼 포기 지점을 뒤로 미룬다**. 필수가 아니라 "Optional"이라 이탈도 낮다.
- **이식:** 견적 요청 플로우를 칩 3단 + 연락처 1장으로. 칩 값은 견적 템플릿/가격대 프리셋과 직결시켜 **입력이 곧 견적 초안**이 되게 한다.

### A4. 공급 총량 카운터 + 접힌 "All Filters"
- **표면:** 사진 그리드 상단
- **URL/샷:** `https://www.houzz.com/photos/kitchen-ideas-and-designs-phbr0-bp~t_709` / `shots/03_photos_kitchen_grid.png`, `05_filters_open.png`
- **관찰:** "1 – 20 of **12,114,876** photos"를 필터 바로 아래 고정. 17개 패싯은 상단 "All Filters" 뒤로 접히고, 자주 쓰는 Style/Color/Size만 노출. 정렬 기본 "Popular Today".
- **이유:** 총량은 **"여기 더 있다"는 무한 공급 신호**로 스크롤을 유도하고, 패싯을 접어 첫 화면을 단순하게 유지한다. (단 패싯 17개는 과잉 — 아래 B7 참고)
- **이식:** 사진/시안 개수 카운터를 필터 인접에 상시 노출, 필터는 3개 + "전체 필터" 시트.

### A5. 카드 내 신뢰 배지 + 단일 행동(Send Message)
- **표면:** 프로 디렉터리 카드
- **URL/샷:** `https://www.houzz.com/professionals/interior-designer/probr0-bo~t_11785` / `shots/12c_pros_cards.png`
- **관찰:** 카드에 ★평점·리뷰수·"VERIFIED HIRES"(예: 49건)·"BEST OF HOUZZ WINNER"·"Pay Online"·"RESPONDS QUICKLY"가 **한 줄 배지열**로 붙고, 행동은 "Send Message" 하나로 수렴. "Sponsored"는 별도 라벨.
- **이유:** 비교 축을 카드 안에서 끝내고(평점·검증·응답성) 행동을 1개로 좁혀 **결정 피로를 줄인다**. 배지는 "무엇을 믿을지"를 대신 골라준다.
- **이식:** 시공사 카드에 실적 배지(시공 건수·검증 계약·평균 응답시간) + 단일 CTA "견적 요청". 광고 카드는 반드시 "광고" 라벨.

### A6. 타이핑 오타에도 결과가 나오는 퍼지 검색 (빈 화면 제거)
- **표면:** 전역 검색 `/query/<term>`
- **URL/샷:** `https://www.houzz.com/query/zzzqqqxyz?opc=home` / `shots/55_empty_search.png`
- **관찰:** 무의미어 "zzzqqqxyz"에도 "1 – 20 of 1,200 photos"가 반환된다(정확 일치 0이어도 유사 결과). 탭(Photos/Professionals/Stories/Discussions)으로 목적 전환도 가능.
- **이유:** 검색 실패 = 이탈. **"0건" 화면을 만들지 않는 것**이 리텐션에 직접 기여한다.
- **이식:** 검색 결과 0건일 때 유사 시안/인기 시안/카테고리로 폴백. "결과 없음" 대신 "이런 건 어떠세요"로.

---

## 회피 (Avoid)

### B1. 가격 숫자 은닉 + 비용 FAQ 회피
- **표면:** Houzz Pro 가격 페이지
- **URL/샷:** `https://www.houzz.com/houzz-pro/pricing`, `https://www.houzz.com/houzz-pro/interior-design-software-pricing` / `shots/30_pro_pricing_plans.png`, `33_pro_pricing_design_plan.png`
- **관찰:** 카드 3장에 금액이 **렌더되지 않는다**(CTA는 "Get a Demo"/"Start Free Trial"). $249는 DOM `data-extra-info`에만 존재. Teams/Enterprise는 숫자 자체가 없음. FAQ "How much does Houzz Pro cost?"의 답은 **숫자 0개**("depends on which plan").
- **증상:** 리뷰에서 "$400 a month", "$149 for 12 months" 등 **사용자가 체감한 숫자와 공개 숫자가 어긋나고**, 그 격차가 불신으로 남는다("hidden fees", "STAY AWAY").
- **대안:** 카드에 금액과 **청구 총액(약정 개월 × 금액)**을 동시 표기. FAQ에 표를 넣는다.

### B2. 12개월 약정·자동갱신을 가격 페이지에 미고지
- **표면:** 가격/체험 퍼널
- **URL/샷:** `/houzz-pro/pricing` (약정 문구 없음), 리뷰 `raw/reviews/houzzpro_all.json`
- **관찰:** 페이지에 "30-day free trial"만 있고 **약정 기간·해지 절차가 없다**. 리뷰: "stuck paying $149 for the full 12 months even if you cancel"(1★), "refuse to let us out of the 'contract'"(1★), "12 month contracts that aren't properly disclosed"(1★).
- **증상:** 계약 조건이 **가입 이후에야 발견**된다. Pro 앱 1★ 73%의 최대 원인.
- **대안:** 체험 CTA 옆에 "약정 없음/12개월" 배지, 해지 3클릭 경로를 설정에 노출, 해지 시 잔여 기간·환불 규칙 명시.

### B3. 가입 직후 역할 분기로 소비자를 공급자 퍼널로 회수
- **표면:** `/signup` 2단계
- **URL/샷:** `shots/25_signup_role_step.png`, `26_signup_role_selected.png`
- **관찰:** 이메일/비번 다음 화면이 **"Which describes you best? Homeowner / Professional"**. Professional을 고르면 Houzz Pro 상품·가격 퍼널로 이탈. GNB에도 "Pricing"이 소비자 메뉴에 1급으로 섞여 있다.
- **증상:** "사진 보러 온 사람"에게 B2B 선택을 강요해 **첫 세션 목적이 흐려진다**. (소비자 앱 리뷰에도 "계정 만들자 이메일 폭격" 불만)
- **대안:** 기본값을 Homeowner로 두고, Pro는 **행동 기반 승격**(사진 5장 저장·견적 2회 요청 시 배너). 가입 화면에서 Pro 선택은 "나중에" 접기.

### B4. 명칭과 실체 불일치 — Ideabook이 매거진이 됨
- **표면:** `/ideabooks`
- **URL/샷:** `https://www.houzz.com/ideabooks` / `shots/11_ideabooks_magazine.png`
- **관찰:** "Ideabook"은 Houzz의 대표 저장함 이름인데, 해당 URL의 H1은 **"Houzz Magazine: Tips From the Experts"**. 사용자 보관함은 계정 메뉴로 밀려났고, GNB "Ideas"도 매거진으로 연결된다. `/ideabooks/research`는 리서치 리포트.
- **증상:** "내가 저장한 것"을 찾으려던 사용자가 콘텐츠 목록을 만난다. 저장 기능의 재방문 동선이 끊긴다.
- **대안:** 저장함 URL을 `/my/ideabook`처럼 **소유격 경로**로 고정하고, 콘텐츠는 별도 네임스페이스(`/magazine`).

### B5. AI 기능을 전부 로그인·reCAPTCHA 뒤로, 샌드박스 없음
- **표면:** 모든 Pro AI CTA(`Start Free Trial`), 가입 폼
- **URL/샷:** `https://pro.houzz.com/for-pros/software-ai-ar-tools`, `/signup/ps=1/...` / `shots/34_pro_ai_ar_tools.png`, `45_trial_signup_gate.png`, `25_signup_captcha.png`
- **관찰:** AI/AR 기능은 **마케팅 페이지 + 동영상**뿐, 웹에서 결과물을 만져볼 수단이 없다. 체험은 계정 + Google **reCAPTCHA v2 체크박스**("Please check the checkbox to continue:")를 통과해야 시작. 3D는 월 415회 상한.
- **증상:** "AI가 좋다더라"를 **믿을 근거를 가입 전에 못 만든다**. 리뷰의 "AI is free if you don't buy houzz" 같은 조롱이 붙는다.
- **대안:** 샘플 도면 1장 + "3D로 변환해보기" **무로그인 데모**(결과 워터마크), 체험 시작 시 reCAPTCHA 대신 이메일 매직링크. 상한은 체험 화면에 미리 표기.

### B6. 유령 기능 — 진입점 없는 AR/인룸
- **표면:** 소비자 사진 상세·GNB·스토어 설명
- **URL/샷:** `/view-in-my-room` 404, `/room-boards` 404, `/visual-match` 404, `/shop` 403 / `shots/18_lightbox_detail_anatomy.png`
- **관찰:** "View in My Room 3D"·"Visual Match"·"Room Board"는 **어디에도 입구가 없다**. 사진 상세 DOM에 제품 태그·인룸 문자열 0. 스토어 설명(2026-12)에도 해당 단어 없음. 다만 리뷰에는 "View In My Room project is blank" 같은 **고장 증언**이 남아 있다.
- **증상:** 기능이 있다는 기억과 실제 표면이 불일치해 **"없어졌다"는 인식**만 남는다. 3D를 기대한 사용자에게 "It's just photos" 3★.
- **대안:** 기능을 유지할 거면 **사진 상세 액션 행에 상시 노출**(저장 옆), 접을 거면 스토어 설명·GNB에서 함께 제거하고 릴리스 노트로 고지.

---

## 우선순위 (우리 제품 적용 순서)

| 순위 | 패턴 | 기대 효과 | 난이도 |
|------|------|-----------|--------|
| 1 | A3 가이드 인테이크 | 견적 요청 전환·리드 품질 동시 | 낮음 |
| 2 | A1 저장 지점 게이트 | 가입 전환 + 첫 세션 복귀 | 낮음 |
| 3 | A2 AI 요약+근거 | 신뢰·판단 시간 | 중간 |
| 4 | A6 퍼지 폴백 | 이탈 방지 | 낮음 |
| 5 | A4 카운터+접힌 필터 | 탐색 깊이 | 낮음 |
| 6 | A5 배지+단일 CTA | 비교 피로 감소 | 중간 |
| 7 | B5 무로그인 AI 데모 | AI 신뢰 | 중간 |
| 8 | B1/B2 가격·약정 명시 | 1★ 선제 방어 | 낮음 |
