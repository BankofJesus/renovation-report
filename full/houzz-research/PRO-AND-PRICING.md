# Houzz 공급측(Pro) — 프로필 구조·과금·가격·신뢰 장치

> 실측일 2026-12-13 (US/en), `https://www.houzz.com/houzz-pro/*` 및 `https://pro.houzz.com/*`.
> 가격은 **페이지 DOM/Fusion 데이터에 실제로 박혀 있는 값**만 채택했다(스크린샷 + 원문 슬러그 동봉). 화면에 숫자가 안 보이는 플랜은 "문의"로 기록.

---

## 0. 요약

- Houzz Pro는 **5단(Free → Design/Pro → Teams → Enterprise)** 이고, 공개 숫자는 **Pro $249, Design $99/mo(30일 체험 후), 좌석 $50~$60/user/mo** 다. Teams·Enterprise는 **가격 비공개("Let's Talk" / "Contact Sales")**.
- 가격 페이지에서 **비용 FAQ 답변은 숫자를 주지 않는다**("depends on which plan you choose"). 숫자는 DOM `data-extra-info`에만 있고 카드에는 "Get a Demo / Start Free Trial"만 노출되는 **가격 은닉 설계**.
- 수익화는 구독 + **리드/광고** 이중이다. 디렉터리 카드에 "Sponsored" 라벨, Enterprise에 "Houzz Advertising Discount", 별도 "Add an Advertising Package / Get Pricing".
- "Houzz Protect"라는 **공개 보증 프로그램 페이지는 찾지 못했다**(§5). 소비자 신뢰 표면은 배지("Best of Houzz", "Verified Hires", "Pay Online")와 리뷰 총량으로 대체되어 있다.

---

## 1. 플랜·가격 (실측 값)

**1차 출처:** `https://www.houzz.com/houzz-pro/pricing` (`shots/30_pro_pricing_fold.png`, `30_pro_pricing_plans.png`, `31_pro_pricing_full.png`, `32_pro_pricing_compare.png`), 디자이너용 `https://www.houzz.com/houzz-pro/interior-design-software-pricing` (`shots/33_pro_pricing_design_plan.png`)

| 플랜 | 좌석 | 공개 가격 | 페이지에 실제로 보이는 문구 | 근거 |
|------|------|-----------|------------------------------|------|
| **Free** | 1 | $0 | "Try Houzz Pro for Free — No credit card required" · "Just getting started? Explore tools with our Free Plan." · 포함: 3D Floor Planner, Estimates, Invoicing(디자이너판은 Proposals) | 본문 |
| **Design**(디자이너 전용) | 1 | **$0/mo (30일 체험) → 이후 $99/mo** | "Essential features for managing your studio and impressing your clients." | 본문 `$0/mo` + "for the 30 day free trial, then $99/mo" |
| **Pro** | 1 | **$249** (DOM `plan_price:"$249"`) | "Essential tools to get new businesses and solo pros up and running." 포함: Estimates, Invoices & Online Payments, 3D Floor Plans, Assemblies, CRM, File Storage, AI Note-Taking | `data-extra-info` 3회 반복 |
| **Teams** | 5 | **비공개** — "Let's Talk" | "Powerful software built for growing teams—every AI feature, unlocked." BEST VALUE 배지. 포함: Takeoffs, Budget Management, Bid Management, **Premium Profile**, Email Marketing, Custom Website, Dedicated Support | 본문 |
| **Enterprise** | 무제한 | **비공개** — "Contact Sales" / "Let's Talk" | "plus unlimited users and VIP support", Unlimited 2D→3D Conversions, Early Feature Access, **Houzz Advertising Discount**, Enterprise Onboarding/Migration/Support/QBO | 본문 |
| **추가 좌석** | — | **$50/user/mo** (Pro·Teams), **$60/user/mo**(상위 셀) | featureLabel "Additional Users $50 / user / mo", `seat_price:60` | Fusion `featureDetail` |
| **3D 변환 상한** | — | 무료 초과분 무과금 | 각주 1: "**Fair use limit of 415 3D model conversions per month** applies. Additional model conversions are available at no extra charge" | 본문 각주 |
| **광고 패키지** | — | "Get Pricing" | "Stand out to local, hiring homeowners with targeted ads tailored to your business." | 본문 |

### 가격 은닉 실측
- 카드 3개에는 금액이 **전혀 렌더되지 않는다**. CTA는 "Get a Demo"(전 플랜) / "Start Free Trial"(Pro)뿐 → **숫자를 보려면 데모 폼 또는 가입**을 거쳐야 한다.
- 금액은 `data-extra-info` JSON에만 존재: `{"pro_growth_variation_name":"Free Trial","is_deemphasized":false,"plan_price":"$249","houzz_pro_plan_type":"Pro"}`.
- Teams·Enterprise는 DOM에도 숫자 없음(`plan_price` 키 없음) = **순수 영업 견적**.
- FAQ "How much does Houzz Pro cost?"의 답변 전문: *"The cost of Houzz Pro depends on which plan you choose. We have affordable options available for every business. See the different plan types here and choose the best option for you."* → **숫자 0개** (`raw/pro_pricing_faq.txt`).

### 전환 장치
- **30일 무료 체험**(Pro·Design), "No credit card required"(Free), **ROI 계산기**(디폴트 결과: 연 매출 증가 $195,721 · 39% · 추가 프로젝트 $156,294 · 건당 업차지 $39,428, "Image shown for illustration purposes only").
- CTA 계층: `Start Free Trial`(1차, Pro) → `Get a Demo`(2차) → `Contact Sales`(Enterprise). 체험 진입은 **계정 생성 + reCAPTCHA**로 `/signup/ps=1/...` (`shots/45_trial_signup_gate.png`), 데모는 **B2B 리드 폼**: `https://www.houzz.com/houzz-pro/demo-request` — 필수 필드 First/Last Name, **Business Email, Mobile Number, Business Name, 역할, Annual Revenue**, 관심 기능, SMS 수신 동의 (`shots/46_demo_request_form.png`).

### 가격의 실사용자 체감 (앱 리뷰 교차검증)
- "you're gonna need to most expensive **$400 a month** package… **trapped** in the package for a full year" (1★, 2025-05-26) → 공개 $249와 체감 $400의 괴리(애드온·좌석 합산 추정).
- "**$149** for the full 12 months even if you cancel" (1★, 2026-06-07) · "Beware that this auto renews and they refuse to let us out of the 'contract'" (1★, 2026-04-06) · "12 month contracts that aren't properly disclosed" (1★, 2026-03-03).
- **요약: 표시 가격 ≠ 청구 총액, 그리고 12개월 락인.** 가격 페이지 어디에도 "12개월 약정" 문구는 없다(체험 30일만 표기).

---

## 2. 프로 프로필 구조 (소비자 접점)

**표본:** `https://www.houzz.com/professionals/interior-designers-and-decorators/soko-design-pfvwus-pf~1168091197` (`shots/15_pro_profile.png`)

| 블록 | 내용 |
|------|------|
| 헤더 캐러셀 | "Item 4 of 10" — 상위 프로 10곳을 프로필 안에서 넘겨봄(이탈 방지) |
| 신원 | 이름, ★5.0 "10 Reviews", 배지 **Pay Online**, 카테고리, **Responds Quickly** |
| 액션 | Write a Review · Share(프로필 URL `https://www.houzz.com/pro/sokodesign` 클립보드 복사) · **Save** |
| 탭 | About Us / Projects / Business / Services / Areas / Credentials / Reviews / FAQs / Ideabooks |
| 자격·수상 | "Online consultation", "**13x Best of Houzz winner**", "References available", "Allied, ASID" |
| AI 요약 | Profile Summary + Clients Like Most + Things to Know (자동생성 고지) — `FEATURES.md` F1 |
| 포트폴리오 | 15 Projects, 룸별 필터, "Load Next 6 Projects" |
| 리뷰 | 정렬 4종(Highest/Lowest/Most helpful/Newest/Oldest), Helpful 카운트 |
| FAQ | 5문항 자동 생성, "Edit FAQs" |
| **문의** | Send Message(가이드 인테이크 → 연락처) — `JOURNEY.md` §2.8 |

**공급자 과금과 직결되는 표면:** Premium Profile(Teams 이상 포함 기능)이 프로필 상단 노출·배지·캐러셀 참여를 좌우한다. 디렉터리 카드에는 **"Sponsored"** 가 명시되고(`raw/pros_directory.txt`에 문자열 확인), Enterprise에는 **"Houzz Advertising Discount"** 가 번들된다 — 즉 **프로필은 유료 광고 인벤토리**.

---

## 3. 리드(수요) 판매 구조

- **매치 위저드**: 디렉터리 상단 "Answer questions about your project · Get connected with pros for free · Hire the right pro with confidence [Get Started]" (`shots/13_match_wizard_1.png`).
- **멀티 프로 문의 장려**: 문의 폼 체크박스 "Save this message to reuse with other pros" → 같은 리드를 여러 프로에게 재판매하기 쉬운 구조 (`shots/17c_intake_step3.png`).
- **리드 품질 배지**: "Responds Quickly", "Hired on Houzz", "**VERIFIED HIRES**"(예: "49 VERIFIED HIRES"), "BEST OF HOUZZ WINNER" — 유료 회원의 리드 경쟁을 배지로 정당화.
- 리뷰 증언(부정): "**bogus leads**" · "They don't give you direct clients number or email… they want to keep the lead and send it to multiple other source" (1★, 2025-03-07) · "Sent me customers that needed services I didn't offer" (1★, 2025-05-14).
- 리뷰 증언(긍정): "makes it tremendously easy to keep up with multiple projects and leads at the same time" (5★, 2025-11-14).

**판정:** 수익모델의 본체는 구독이지만 **리드 재판매가 신뢰 리스크의 진앙**이다. Houzz는 이를 배지·응답속도 지표로 상쇄하려 한다.

---

## 4. 인증·리뷰·수상 체계

| 장치 | 실체 | 근거 |
|------|------|------|
| Best of Houzz (13x 등) | 매년 시상, 프로필 상단 반복 노출 | 프로필 실측 |
| Verified Hires | 리뷰 작성자와 실제 계약 연결을 인증하는 배지 | 디렉터리 카드 "49 VERIFIED HIRES" |
| Pay Online | 결제 수단 연결 배지 | 프로필/카드 |
| 리뷰 게재 규칙 | "Why does it say my review cannot be published?" 문서 존재(000005552) — 검증 절차 있음 | help.houzz.com 검색 결과 |
| 리뷰 총량 자랑 | 푸터 "1M+ Total Number of Reviews Left by Homeowners" · "325,046 Local Projects" · "1,499 Local Pros" | 디렉터리 푸터 |

---

## 5. "Houzz Protect" — 공개 문서 부재 (실측)

시도한 표면과 결과:

| 시도 | 결과 |
|------|------|
| `https://www.houzz.com/houzz-protect` | **404** — "The page you requested was not found." |
| `https://www.houzz.com/protect` | **404** |
| `https://www.houzz.com/houzz-pro/houzz-protect` | **404** (`Cannot GET /houzz-pro/houzz-protect`) |
| `https://pro.houzz.com/protect` | **503** |
| 사이트 검색 `/query/Houzz%20Protect` | 사진 1,843건 fuzzy 결과만, 프로그램 안내 페이지 없음 (`shots/57_houzz_protect_search.png`) |
| Help Center `"Houzz Protect program"` | 15+ 결과 상위 전부 무관(개인정보·보안 FAQ). 유일한 직접 매치는 FAQ **"How does Houzz protect my data?"** (데이터 보호) | 
| 가격 페이지·앱 스토어 설명문 | "Protect" 문자열 0건 (앱 설명은 "protect your margins" 같은 동사형만) |

**기록:** 2026-12-13 현재 "Houzz Protect"라는 이름의 **소비자 보증 프로그램은 공개 웹에서 검증 불가**. (내부 명칭이거나 종료된 것으로 보이나, 근거 없이 단정하지 않는다.) 실제 신뢰 장치는 §4의 배지 체계다.

---

## 6. 국제화·확장 신호

- 다국어: 프로 앱 9개 언어(DA/EN/FR/DE/IT/JA/RU/ES/SV), iOS 최소 17.0, 4+ 등급.
- 국가 선택 푸터 "Select country" · Houzz Canada/UK 등 별도 도메인 링크.
- Enterprise 번들에 "Enterprise Migration Team / Enterprise QBO Support" — **경쟁 솔루션으로부터의 이관**을 상품화.

---

## 7. 우리 제품(사진→시안→견적) 관점

**가져올 것**
1. **좌석 과금 + 플랜 티어로 AI 기능 잠금**(Takeoffs=Teams) — AI 원가를 상위 플랜에 태우는 합리적 설계.
2. **프로필 = 영업 자산** 구조(포트폴리오·자격·리뷰·응답속도). 우리 견적 앱의 시공사 프로필도 "리드 품질 지표"를 전면에 둘 것.
3. **가이드 인테이크**(유형→시기→예산→연락처)로 리드 품질 확보.
4. 무료 체험 30일 + "No credit card" — 진입 마찰 최소화.

**피할 것**
1. **가격 숫자 은닉**(카드에 금액 없음, FAQ도 회피) — 리뷰에서 "$400", "$149", "12개월 락인" 불신이 반복된다.
2. **12개월 약정 미고지** + 해지 지연.
3. **같은 리드를 여러 프로에 재판매**하면서 상세 고지 부재.
4. "Protect" 같은 **이름만 있는 보증**(공개 페이지 없음) — 실제 보증 조건을 문서화하지 않으면 신뢰 자산이 아니라 의심 자산이 된다.

---

## 8. 수익화·성장 수단 총람 (항목 5 대응)

| 수단 | 실체·근거 | 상태 |
|------|-----------|------|
| **Pro 구독** | 5단 플랜, Pro $249, Design $99/mo, 좌석 $50~60/user/mo, 30일 체험 → 12개월 청구 | **주 수익원** (`/houzz-pro/pricing`) |
| **리드 판매** | 매치 위저드 → 프로 문의. "Save this message to reuse with other pros"로 동일 리드 다수 프로 배분. 리뷰에 "리드를 붙잡고 다른 곳에 재판매" 불만 | 운영 중 |
| **광고** | 디렉터리 카드 "Sponsored" 라벨(`raw/pros_directory.txt`), "Add an Advertising Package / Get Pricing", Enterprise에 "Houzz Advertising Discount" | 운영 중, **가격 비공개** |
| **제품 아웃바운드(제휴)** | Shop Houzz는 Cart.com 위탁 운영이었고 **2026-05 이후 "no longer available"**(`/products`, help 000005748). 현재 제품 구매는 프로/브랜드 사이트로 외부 이탈 | **중단** |
| **국제화** | 앱 9개 언어, 푸터 "Select country", Houzz Canada/UK 등 지역 사이트 | 운영 중 |
| **이메일/뉴스레터** | 격주 Houzz Newsletter(앱 설명), 리뷰에 "하루 10~15통 스팸" 불만 | 운영 중, **평판 리스크** |
| **B2B 이관 상품화** | Enterprise 번들 "Migration Team / QBO Support" — 경쟁 솔루션 이탈 고객 흡수 | 운영 중 |

**구조적 관찰:** Houzz의 수익은 **광고·리드·구독의 3중**이며, 소비자는 "무료 사진/매거진"으로 모이고 그 트래픽이 프로에게 판매된다. 따라서 소비자 기능(인룸·쇼핑)의 ROI는 **리드/구독 전환에 기여하는 한**에서만 인정된다 — Shop 종료와 인룸 은퇴는 이 논리와 정합한다.

**우리 제품 시사:** 우리가 사진→시안→견적을 하면, Houzz가 버린 "제품 태그·인룸·쇼핑 연결"이 **비어 있는 수익 레인**이다. 제휴(outbound)는 Houzz가 포기한 영역이므로 초기 차별화 축으로 쓸 수 있다.
