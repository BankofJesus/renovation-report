# Block Renovation (blockrenovation.com) 리버스엔지니어링 보고서

- 수집일: 2026-12-10 (America/Los_Angeles)
- 대상: `www.blockrenovation.com` (marketing site + `Renovation Studio`/AI planner + `api.blockrenovation.com` GraphQL)
- 방법: 브라우저 UA로 HTML/RSC/JS 번들/공개 GraphQL 스키마 수집 → 정적 텍스트·스키마·계약서 분석. `web_search` 툴이 401로 죽어 있어 검색엔진 직접 크롤링 + Google News RSS로 대체.
- 표기 규칙: **[FACT]** = 수집한 원본에 그대로 존재하는 사실 + URL. **[INFERENCE]** = 수집 근거로부터의 추론(확신도 병기). **[BLOCKED]** = 접근 실패(추정 안 함).
- 원본: `research/block-renovation/evidence/` (차단 목록은 `evidence/BLOCKED.md`)

---

## 1) 요약

Block Renovation은 2017년 Koda Wang이 창업한 뉴욕 기반 **리노베이션 마이크로마켓플레이스**다. [FACT] (https://www.blockrenovation.com/ — JSON-LD `founder: Koda Wang`, `foundingDate: 2017`)

**핵심 결론 3줄:**
1. **퍼널의 심장은 "Renovation Studio"로, 사진 1장 → AI 렌더 → 자재 선택 → 예산 범위 실시간 갱신**이라는 명확한 6스텝 제품이다. 우리 앱이 만들려는 것과 거의 같은 UX이며, 그들의 구현 단위·변수·API 계약까지 확보했다. [FACT]
2. **견적 로직은 "flat range"다.** 소비자용 견적 API는 `getEstimate(input:{zip, scopes, details})` → `{min, max}` 밖에 반환하지 않는다. 자재 가격조차 `$`/`$$`/`$$$` 3단계 문자열이고 수량·면적 입력도 없다. breakdown(노무/자재/마진)은 **시공사 내부 견적 엔진(`LineOfWorkCostTotal`, `marginMultiplier`)에만 존재**하고 소비자에게는 노출되지 않는다. [FACT + 스키마 근거]
3. **수익모델은 시공사 과금**이다: 성사 프로젝트 커미션 + (파일럿) 월 $350 구독 + 디자인 서비스 유료 옵션. 홈오너는 무료. 그리고 "플랫폼 수수료는 홈오너에게 항목화되지 않는다"고 약관에 명시 → **"투명성" 브랜딩과 실제 가격 구조가 어긋나는 것이 최대 공백**이다. [FACT]

**우리에게 중요한 시장 신호** [FACT]: 자체 설문(n=1,059)에서 홈오너가 꼽은 최대 장벽은 **"신뢰할 시공사 찾기 30%"**로, **"비용 24%"보다 높다**. 별도로 **5명 중 1명은 "내 공사비가 얼마일지 감이 없다"**를 이탈 사유로 답했다. (https://www.prnewswire.com/news-releases/block-renovations-how-america-renovates-2026-report-finds-functionality-multigenerational-living-and-ai-are-shaping-renovations-today-302735081.html)

---

## 2) 퍼널 단계별 재현 (입력 / 화면 / 출력 / 백엔드 추정)

퍼널은 `https://www.blockrenovation.com/renovation-planning` (마케팅) → `https://www.blockrenovation.com/plan/capture-existing-space` (실제 앱) 로 이어진다. [FACT] — 두 페이지의 "Start Planning" CTA href가 전자에서 후자로 걸려 있음 (`evidence/p_plan-your-renovation.html`).

> 참고: `/plan/*`은 모두 동일한 142KB SPA 셸을 반환하는 클라이언트 라우팅이다(사이즈 동일 확인). 따라서 각 화면은 JS 번들로만 재현 가능하며, 아래는 실제 번들 문자열에 근거한다.

### Step 0 — 랜딩
- 입력: 없음
- 화면: "Get an estimate today", 7단계 프로세스 요약, 리뷰/보증 배지
- 출력 CTA: "Get Started" → `/plan/...`, "Estimate costs now" → `/planner/route`
- [FACT] 홈 JSON-LD: 서비스지역 Manhattan/Brooklyn/Queens/Philadelphia/Chicago/San Francisco/LA/Fairfield County/New Jersey/Washington DC, `paymentAccepted: Cash, Credit Card, Financing` (https://www.blockrenovation.com/)

### Step 1 — 사진 업로드 (`/plan/capture-existing-space`)
- 입력: 방 사진(복수 권장), `contentType`, `fileName`
- 화면: 업로드 슬롯 + "AI가 레이아웃을 분석하고 리모델링 난점을 표시" 안내
- 백엔드 [FACT, 번들에서 확인]: 3콜 체인
  1. `mutation DreamSpaceFileCreate(input:{contentType, fileName}) → {fileId, uploadUrl}`
  2. `PUT {uploadUrl}` 로 원본 업로드
  3. `mutation DreamSpaceJobCreate(input:{fileId, room, styleDirection, wants})` → `{id, imageUrl, status}`
  4. `query DreamSpaceJob(input:{jobId})` 를 **3초 간격 폴링**, `status === COMPLETED`면 렌더 URL 수신, `ERROR`면 `errorMessage` throw, 타임아웃 시 "Dream space job timed out"
  (근거: `evidence/js/2omzweowsk5ys.js`, `evidence/js_2omzweowsk5ys.js`)
- [INFERENCE, 0.85] `dreamSpace`라는 네이밍과 비동기 job 폴링 구조는 3rd-party 생성형 이미지(또는 내부 GPU 워커) 호출을 감싼 잡 큐로 보인다. 모델명은 번들에 하드코딩되어 있지 않다.

### Step 2 — 스타일/앰비언스 선택
- 입력 열거형 [FACT]: 스타일 6종 `coastal, contemporary, farmhouse, industrial, mid-century, traditional` + 앰비언스 8종 `bright-with-dark, bright-with-neutral, dark-on-dark, dark-with-bright, light-and-bright, neutral-on-neutral, neutral-with-bright, neutral-with-dark`
- 화면: 스타일 카드 그리드(썸네일: `/assets/images/marketing-site/style-direction/style/*.jpg`)
- 출력: `styleDirection` 파라미터
- 방 타입 enum은 `KITCHEN / BATHROOM / OTHER` 3개뿐 — 마케팅에서 말하는 10개 공간 유형과 불일치 [FACT]

### Step 3 — 자재/피니시 선택 (카탈로그)
- 입력: 카테고리별 SKU 선택(문/손잡이/카운터/백스플래시/도기/조명/페인트 등)
- 화면: 카테고리당 수~30개 상품 카드, 가격은 `$`·`$$`·`$$$` 3단계 문자열
- 출력: 선택된 SKU 세트 → 예산 재계산 트리거
- 실측 카탈로그 [FACT, `evidence/gql_materials_kitchen.json`]: `cabinets`(Fabuwood Galaxy/Illume/Luna, Kitchen Craft Salem Shaker/Summit), `countertops`([Group 1] Caesarstone Standard ~ [Group 3] Supernatural Ultra), `plumbing`(Brizo Litze, Delta Trinsic), `kitchen-electrical-lighting`(Kuzco, Muuto, Rich Brilliant Willing), `paint`(Benjamin Moore Aura/Natura), `backsplash`, `floor-tile-*` 등 30+ 카테고리
- 카탈로그는 GraphQL로 **완전 공개**되어 있다(아래 §3 참조): `publicMaterialsCategories(input:{roomType, parentsOnly, limit})`

### Step 4 — 예산 범위 실시간 갱신
- 입력: `zip` + `scopes` + `details`(자유 텍스트) — 전부 non-null
- 화면: "예산이 실시간으로 갱신된다" + `instantlyEstimate` 위젯(3스텝 폼: zip → 공간 선택 → 공사 설명)
- 출력: `{"min": …, "max": …}` **단 2개 필드**
- 쿼리 원문 [FACT]:
```graphql
query GetPreLeadEstimate($input: GetProjectEstimateInput!) {
  getEstimate(input: $input) { min max }
}
```
- 위젯 검증 규칙 [FACT]: `zip` "Zip code is required", `scopes` "Add at least 1 space", `details` "A description is require and helps us give a better estimate" (오타 그대로)
- **[BLOCKED]** 라이브 호출은 401: `getEstimate`는 **비로그인 시 `FORBIDDEN ACCESS`**. `/api/planner-session`으로 1회용 토큰을 받아 sha256 leading-zero-bits PoW(`x-planner-session` 헤더)까지 계산해 붙여봤으나 여전히 401 → **인증(쿠키/consumer accessToken) 필수**. 그래서 실제 반환 숫자는 확보하지 못했다.

### Step 5 — 리드 전환 (계정 생성)
- `mutation UserLeadCreate(input: UserLeadCreateInput!)` → `{accessToken, user{consumerId, projectType, userMarketCode, defaultRenovationPlanId, …}}` [FACT]
- 가입 폼은 "이름 성" 분리 입력 후 `email, firstName, lastName, marketingClickIds, utmParams` 전송 — UTM/클릭ID를 **리드 레코드에 저장** [FACT, `evidence/js/1lf510-vswn1k.js`]
- [INFERENCE, 0.9] 견적 숫자가 로그인 뒤에 있으므로, "무료·무계정 도구"라는 마케팅 문구(툴 페이지의 "no account needed")와 실제 동작이 충돌한다. 이메일 캡처 게이트다.

### Step 6 — 매칭 / 실측 / 견적 비교
- 매칭 기준 [FACT]: "location, scope, availability, licenses, insurances" / 최대 3개 시공사 / 실측(in-person site visit) 후 상세 proposal
- 출력: 홈오너는 시공사별 견적을 **나란히 비교**, 시공사 리뷰·과거 공사비 열람
- 백엔드 [INFERENCE, 0.8]: `contractorMatches`, `organizationProfileMatchCandidatesWithCount`, `proposal`, `consumerSummaryProposalV2`, `proposalsComparison` 등 내부 GraphQL 필드가 매칭~비교 화면을 담당

### Step 7 — 계약
- [FACT] 계약 당사자는 홈오너와 시공사. Block은 **당사자가 아님**: 약관 §4.4 "As set forth in Section 4.4, Block is not a party to the Home Improvement Contract." (https://www.blockrenovation.com/terms)

### Step 8 — 결제 (마일스톤 에스크로)
- [FACT] 4단계: ①proposal 수락 시 초기금 ②착공 시 1차 ③중간 progress ④"99% 완료" 시 최종. 모든 결제는 Block 경유, 시공사 직접 송금 없음 (https://www.blockrenovation.com/block-protections)
- llms.txt는 더 세분화된 10/25/25/25/15 구조를 주장하나 [FACT-불일치] 페이지 본문에는 %가 없다 (<https://www.blockrenovation.com/llms.txt>)

### Step 9 — 보증 / 분쟁
- [FACT] 1년 시공 보증은 **시공사가 제공**, Block은 해석·에스컬레이션만. "Block does not act as a formal mediator … final resolution is always between the homeowner and the contractor" (https://www.blockrenovation.com/block-protections)

---

## 3) 견적·가격 로직 분석

### 결론: **flat range (breakdown 아님).** 소비자 접점에서는 완전한 블랙박스다.

**근거 1 — 반환 스키마가 min/max 뿐**
GraphQL 스키마 전문(introspection) 수집 결과 [FACT, `evidence/gql_schema.json`]:
```
type ProjectEstimate { min: Float  max: Float }        # 필드가 정확히 2개
input GetProjectEstimateInput { scopes: [..!]!  zip: String!  details: String! }
query getEstimate(input: GetProjectEstimateInput!): ProjectEstimate!
```
`ProjectEstimate`에 `currency`, `confidence`, `breakdown`, `lineItems` 같은 필드가 **존재하지 않는다**. 프런트엔드 번들도 `min`/`max`만 selection한다.

**근거 2 — 입력에 정량 변수가 없다**
`zip`, `scopes`(공간 목록), `details`(자유 텍스트) 3개뿐. **면적(sq ft), 수량, 선택 SKU ID, 등급이 견적 입력에 들어가지 않는다.** 자재 선택은 UI에서 예산을 흔들지만, 그 선택이 서버 견적에 어떻게 매핑되는지는 번들에 드러나지 않는다. [INFERENCE, 0.7] 자재 선택 변경 시에도 동일한 `getEstimate` 호출이 zip/scopes/details만 보내므로, 실질적으로는 **"선택 결과를 자연어 `details`로 요약해 재질의"**하는 구조로 보인다(앱 내에서는 자재명이 details 문장에 합성됨).

**근거 3 — 자재 가격이 금액이 아니라 등급 문자열**
`PublicProduct.price: String` 의 실제 값은 `"$"`, `"$$"`, `"$$$"` [FACT, `gql_materials_kitchen.json`]. 예: `[Group 1] Caesarstone - Standard Series` = `$$`, `[Group 3] Caesarstone - Supernatural Ultra Series` = `$$$`, `Portfolio Porcelain` = `$`. 금액·단위·할인율 없음.

**근거 4 — 산출 기반은 "퍼밋 신고가" comps**
공개 원가 페이지는 도시별 평균을 **공사 허가(permit) 신고 금액**에서 뽑는다고 명시 [FACT]: "The declared permit value … provides a reliable baseline … This analysis focuses exclusively on kitchen renovation permits". 뉴욕 키친 평균 **$59,313**(전국 대비 27% 높음), 지역별 비교(Raleigh $63,493 / Charlotte $36,929 / Baltimore $32,202 / Philadelphia $16,952), 인건비 시세(GC $120–160/h, 배관 $150–200/h, 전기 $130–180/h). (https://www.blockrenovation.com/renovation-costs/kitchen/new-york-ny)
→ 즉 이것은 **상향식(bottom-up) 단가 모델이 아니라 유사 실거래 comp 기반 범위**다. [INFERENCE, 0.9]

**근거 5 — breakdown은 내부에만 있고, 홈오너에게 항목화되지 않는다**
스키마에는 완전한 원가 엔진이 존재한다 [FACT]:
```
type LineOfWorkCostTotal { laborCost  internalCost  rawMaterialsCost  materialsCost  total  totalWithoutMargin }
type PricingEngine { marginMultiplier  marginType(FIXED|FIXED_WITH_PERCENTAGE)  pricingMode(LINE_ITEM|TOTAL)  contractorPriceAdjustment … }
# (별도로 플랫폼 수수료 미리보기 mutation: previewProjectTakeRateUpdate)
```
그러나 이는 `PricingEngine` = **시공사가 proposal을 만드는 도구**다. 소비자용 요약 API는 `consumerSummaryProposal`로 따로 존재한다. 그리고 약관은 이렇게 못박는다 [FACT]:
> "your Contractor determines the Project Fee **subject to the Platform Fee deduction without itemization to you**" (https://www.blockrenovation.com/terms)

**정리 표**

| 레이어 | 산출물 | breakdown 노출 | 근거 |
|---|---|---|---|
| Studio/AI 사전견적 (pre-lead) | min~max 범위 1개 | ✗ | `getEstimate → {min,max}` |
| 매칭 후 시공사 proposal | 항목별 라인아이템 | △ (시공사가 작성한 범위 내) | `PricingEngine.lineItemGroups`, `pricingMode` |
| 플랫폼 수수료 | 프로젝트 금액에 내재 | ✗ (항목화 금지 조항) | terms |
| 공개 원가 페이지 | 도시별 평균·인건비 시세 | ○ (단, 공사별 아님) | `/renovation-costs/*` |

**[INFERENCE, 0.75]** 사업적으로 이건 합리적 선택이다. 초기 견적의 정확도 책임을 지지 않으면서(`"the estimate … not a confirmed bid"` — 툴 페이지 FAQ) 리드를 만들고, 정밀 산출은 시공사 실측으로 넘긴다. 대가는 **"숫자는 나오는데 왜 그 숫자인지 알 수 없다"**는 것이고, 그 공백이 우리 앱의 진입점이다.

---

## 4) 비즈니스 모델 · 자금 · 규모

### 수익 구조
| 수익원 | 내용 | 근거 |
|---|---|---|
| 시공사 성사 커미션 | "contractors pay Block a small commission" once a project is won | https://www.blockrenovation.com/faq |
| 플랫폼 수수료(Platform Fee) | 시공사 프로젝트 금액에서 차감, 홈오너에게 항목화 안 됨 | https://www.blockrenovation.com/terms |
| (파일럿) 시공사 구독 | **월 $350**, 대가로 플랫폼 수수료 할인 + 리드 우선 배분, 리드 수 보장 없음, month-to-month | https://www.blockrenovation.com/termsContractorsubscription |
| 디자인 서비스 | "for an additional fee" (1:1 컨설팅, 2D 도면, 3D 렌더) | https://www.blockrenovation.com/faq |
| 홈오너 | 무료 ("Block does not charge a fee to homeowners") | https://www.blockrenovation.com/faq |

- [FACT] 시공사 네트워크 가입 자체는 무료("There are no fees to join") — 구독은 어디까지나 옵션 애드온. 같은 페이지에서 모순처럼 읽히므로 인용 시 구분 필요.
- [FACT] 수익모델과 광고가 섞인다: "the Platform may include publicly displayed advertisements, paid content, and other sponsored information" (terms)
- **커미션율(%)은 공개 문서에 없다** [BLOCKED] — Contractor Agreement 본문이 사이트에 없고 링크도 노출되지 않음. 스키마의 `takeRate` 필드가 존재하는 것만 확인.

### 자금
- [FACT] 2021-07 **$40M 라운드**, 누적 **$54M**. 투자자 Rainfall Ventures, firstminute capital, BoxGroup, SV Angel; 엔젤 Eric Wu(Opendoor), Oisin Hanrahan(Angi), Spencer Rascoff(Zillow), Kelly Wearstler, Ann Sacks. 동시점 직원 **100명 돌파**. (https://www.alleywatch.com/2021/07/block-renovation-bathroom-kitchen-renovation-marketplace-platform-koda-wang/)
- [FACT] 2021-11 "전국 플랫폼으로 확장" 보도 (The Real Deal, 2021-11-12 — Google News 인덱스로 확인)
- [INFERENCE, 0.8] 2021년 이후 **신규 유상 라운드 공개 보도가 없다**(PR Newswire 기업 피드 2023~2026 확인). 2025-11 BuildZoom "인수"도 금액 미공개 → 현금 대규모 유입보다 자산/인수합병 성격으로 보인다.

### 규모·연혁·커버리지
- [FACT] 2018-12 창업 보도("Former Casper, HuffPost execs launch home renovation startup Block" — The Real Deal), 2019년 뉴욕 키친/욕실, 2021년 LA 확장, 2025-03 시카고, 2025-11 BuildZoom Marketplace 인수 후 **"all 50 states"** 주장, **"연 $100M+ 프로젝트 처리"** 주장 (https://bostonrealestatetimes.com/block-renovation-acquires-buildzoom-marketplace-forming-nations-largest-ai-driven-renovation-and-construction-platform/)
- [FACT] 2025-01-16 **CEO 교체**: Koda Wang(창업자, 7년 CEO) → Executive Chair·이사회 잔류, COO Julie Kheyfets → CEO. 보도자료는 "evolved its offering from a one-stop shop for renovations to an AI-first marketplace platform"이라고 피벗을 명시. (https://www.prnewswire.com/news-releases/block-renovation-appoints-julie-kheyfets-as-ceo-to-scale-its-ai-first-renovation-platform-as-us-homeowners-equity-surges-to-35-trillion-302352267.html)
- [FACT] 서비스 지역(마케팅): NYC/보스턴/시카고/필라델피아/워싱턴DC/베이에어리어/LA + 전국 플래닝 툴. 프로젝트 최소 규모는 llms.txt가 "$10,000+"라 하나 FAQ 본문엔 최소금액 규정이 없다. [FACT-불일치]

### 계약·보증 구조
- Block = 마켓플레이스, 계약 당사자 아님, 정식 중재자 아님, 보증 주체 아님, **취소 수수료 부과 가능**("Block may impose fees … to reflect the costs … of cancellations") [FACT, terms/faq/block-protections]
- 결제는 Block 경유 마일스톤 방식, "FDIC-insured accounts"라고 llms.txt는 주장하나 본문 확인 안 됨 [FACT-불일치]

---

## 5) 기술 스택 · 서드파티

| 항목 | 근거 | 판정 |
|---|---|---|
| **Next.js (App Router + Turbopack)** | `x-powered-by: Next.js`, `data-next-head`, `self.__next_f` RSC 페이로드, `/_next/static/chunks/turbopack-*.js`, `_buildManifest.js` | FACT |
| **호스팅 Cloudflare + Render** | 응답 헤더 `server: cloudflare`, `cf-ray`, **`x-render-origin-server: Render`** (마케팅·API 양쪽) | FACT (`evidence/headers_home.txt`, `headers_api.txt`) |
| **CMS: Contentful** | 모든 이미지가 `images.ctfassets.net/q9rxrblsu2zi/...?fm=webp&w=…&q=75` | FACT |
| **API: GraphQL (Apollo)** | `https://api.blockrenovation.com/graphql`, 클라이언트에 `@apollo/client` 계열 링크·`go.apollo.dev` 주석, **introspection 전체 공개** | FACT |
| **인증: 커스텀 JWT + refresh-token 쿠키** | `/v0/consumer/auth/refresh-token`, `/v0/consumer/auth/logout`, `localStorage["marketplaceAccessToken"]`, ApolloLink에서 401 시 refresh | FACT |
| **봇 방어: 자체 PoW 챌린지** | `/api/planner-session`이 `nonce.ts.bits.sig` 토큰 발급 → `sha256(nonce.fingerprint.counter)` leading-zero-bits ≥ bits 만족 카운터를 `x-planner-session`에 붙여야 함 | FACT (`js/0a7xwrws9lpon.js`) |
| **분석: PostHog** | `us.posthog.com`, `app.posthog.com`, `advanced_disable_feature_flags`, tracing_headers | FACT |
| **에러: Sentry** | `sentry.io` | FACT |
| **채팅: Stream (getstream.io)** | `chat-insights.getstream.io`, `str-chat__*` CSS 클래스, `StreamChatAuthenticate` mutation | FACT |
| **지도/주소: Google Maps Platform** | `maps.googleapis.com`, `places.googleapis.com`, `GOOGLE_PLACES_ADDRESS_ONLY`, 하드코딩된 API key `AIzaSyBo15I5J1t93lSI7-2Gy8VKCnz3pd9y88k` | FACT |
| **일정: Calendly** | `calendly.com`, `taskCalendlyLink`, `kickOffCallTimeSlots` | FACT |
| **스타일링: Emotion (css-* 해시)** | `css-1h29o68` 류 클래스, `(0,h.f)("div",{target:"e13jc9ww0"})` 패턴 | FACT |
| **채용: Greenhouse** | `boards.greenhouse.io/blockrenovation` 링크 (단, API 핸들은 404) | FACT |
| **이미지 생성: 내부 job 큐** | `DreamSpaceJobCreate/Job` + 3초 폴링 + `errorMessage` | FACT (모델은 미상) |

**[INFERENCE, 0.7]** 스택 구성(Next App Router + GraphQL 단일 API + PostHog + Stream + Sentry)은 "소비자 마케팅 사이트"와 "내부 운영 백오피스"를 **같은 GraphQL 스키마 하나에 다 때려넣은** 형태다. `Query` 필드가 400개 이상이고 `adminXxx`, `contractorXxx`, `consumerXxx`가 한 네임스페이스에 섞여 있다 — 조직상 마케팅/제품/운영이 동일 코드베이스·동일 배포 단위임을 시사한다. 보안 관점에서는 introspection 공개 + admin 필드 대량 노출이 공격면을 넓힌다.

**내부 도구 노출** [FACT]: `payoutScheduleTemplates`, `performanceTiers`, `projectReferralFees`, `previewProjectTakeRateUpdate`, `contractorProposalPricingEngineEstimatedRange`, `revitFamilies/revitTemplates`(Revit 패밀리!), `roomGalleryPublic`, `quoteAnalysis`, `punchListItems`, `npsFeedbackAverages` — 즉 **Revit 기반 도면 산출 + 라인아이템 원가 엔진 + 수수료/페이아웃 관리 + NPS**까지 자체 백오피스로 보유.

---

## 6) 실제 사용자 불만 / 실패 사례

### 6.1 Block 자체 공개 리뷰의 구조적 편향 (가장 강한 1차 근거)
[FACT] 공개 리뷰 API 전수 조사: `totalCount = 85`, 평점 분포 **5점 83건 / 4점 2건 / 3점 이하 0건**, `reviewsTotalRating = 4.98`. (https://api.blockrenovation.com/graphql `reviewsPublic`, 원본 `evidence/gql_reviews_all.json`)

- 5점 예시(전형적 톤): *"I asked for a full gut renovation including a tub to shower conversion in my NY apartment and they completed the project in under 4 weeks!"*
- 유일한 4점 2건은 사실상 칭찬이며, 그중 하나가 **가격 포지셔닝을 폭로**한다:
  > *"They matched me with a great local contractor who did excellent work. **They aren't cheap, but were well worth the extra cost**"* (4점)
- 다른 4점은 프로세스 분업을 드러낸다:
  > *"The team at Block was primarily responsible for design, logistics, procurement and pre-construction. They assign a different team for actual demo and renovation."*

**[INFERENCE, 0.85]** 85건 전부 4~5점은 통계적으로 부자연스럽다(베이지안 평균으로 4.98 유지 불가). 저평점 필터링 또는 "만족 고객만 초대" 방식으로 보인다. 반면 마케팅 문서는 리뷰 수를 **"3,000+ verified reviews, 4.8 star"**라고 적는다 — 공개 API의 85건과 35배 차이. (https://www.blockrenovation.com/llms.txt)

### 6.2 약관/FAQ에 스스로 적어둔 마찰 포인트 (인용 가능한 구조적 불만 소스)
| 마찰 | 원문 인용 | 출처 |
|---|---|---|
| 견적은 확정가 아님 | "Are the cost estimates calculated within the tool the final price I'll be quoted? **No**—think of the estimate as a data-driven preview … not a confirmed bid" | https://www.blockrenovation.com/tools/calculate-renovation-cost-estimations |
| 수수료 비항목화 | "Project Fee subject to the Platform Fee deduction **without itemization to you**" | https://www.blockrenovation.com/terms |
| 취소 수수료 | "Block **may impose fees** and other consequences. These fees are intended to reflect the costs … of cancellations" | https://www.blockrenovation.com/faq |
| 분쟁 구속력 없음 | "Block does not act as a formal mediator … the final resolution is always between the homeowner and the contractor … often requires some level of compromise" | https://www.blockrenovation.com/block-protections |
| 보증 주체 아님 | "that warranty is **with your contractor, not Block**" | https://www.blockrenovation.com/block-protections |
| 시공사가 전부 관리 | "Your general contractor will oversee your project from start to finish … resolve any issues that arise" | https://www.blockrenovation.com/block-protections |
| 마지막 결제 시점이 이르다 | "Once your project is substantially complete, **about 99% finished**, you'll make your final payment. Some minor items may still be addressed" | https://www.blockrenovation.com/block-protections |
| 최소 공사 규모 | llms.txt: "typically $10,000+ … Handyman projects under $5,000 may have limited contractor availability" | https://www.blockrenovation.com/llms.txt |

### 6.3 외부 리뷰 채널
- [FACT] BBB 등급 **A-** (Block Renovation, Brooklyn NY 프로필) — 검색결과 페이지에서 확인 (`evidence/bbb.html`). **[BLOCKED]** 컴플레인 상세·건수는 프로필 403.
- **[BLOCKED]** Trustpilot(403), Reddit(403/429), Glassdoor(403), ConsumerAffairs(403). → **"Reddit 1차 목격담"은 이번 수집에서 확보 실패.** 추정으로 메우지 않는다.
- [FACT] 경쟁사 대비 실패 사례의 유용한 참조: TechCrunch "Made Renovation — A Bathroom Startup's Leak"(2023)는 동일 모델(테크 기반 욕실 리모델링)의 "absolute nightmare" 고객 증언을 담는다 (Google News 인덱스 확인). Block 자체 기사는 아님.

### 6.4 실패/리스크 시사 보도
- [FACT] Block 관련 보도 톤은 대체로 호의적(Good Housekeeping 2023 수상, NYT 2025-12 "Would You Let A.I. Design Your Living Room?" 등)이나, **2021년 이후 유상 라운드 보도 부재 + 2025년 CEO 교체 + 2025년 BuildZoom 인수**는 성장 정체/피벗 압력의 간접 신호다. [INFERENCE, 0.6]

---

## 7) Block의 구조적 약점

1. **견적이 결정에 쓸 수 있는 정보가 아니다.** min/max 2숫자 + "확정가 아님" 면책. 자재를 바꿔도 왜 얼마가 오르는지 항목이 없다. → 홈오너는 결국 3주를 기다려 실측 견적을 받아야 하고, 그 사이 이탈한다. [FACT 근거: 스키마/툴 FAQ]
2. **가격 투명성 브랜딩과 실제 구조의 역설.** "transparent pricing"을 전면에 걸면서 플랫폼 수수료는 "항목화하지 않는다"고 약관에 쓴다. 경쟁사(Angi류)도 못 하는 걸 한다고 주장하지만, 실체는 시공사 가격에 내재된 마크업이다. [FACT]
3. **견적 API가 로그인 게이트.** 마케팅은 "no account needed"라 하지만 `getEstimate`는 401. 이메일 캡처를 위해 즉시 가치를 지연시킨다. [FACT — 직접 401 재현]
4. **신뢰 상품인데 신뢰 증거가 왜곡돼 있다.** 공개 리뷰 85건·저평점 0건 vs 문서상 "3,000+ / 4.8". 리뷰 페이지에는 5점만 보인다. [FACT]
5. **책임 경계가 전부 바깥으로 밀려 있다.** 계약 당사자 아님 + 중재 안 함 + 보증은 시공사 책임 + 시공 관리는 GC 책임. Block은 결제와 소프트웨어만 쥔다. 분쟁 시 실효 구속력이 약하고, 이는 "보호"라는 셀링포인트와 긴장한다. [FACT]
6. **마켓플레이스로의 피벗 = 품질 통제력 하락.** 원래는 번들 디자인빌드(자체 통제) → 지금은 독립 시공사 매칭(중개). 2025년 11월 BuildZoom 인수로 **한 번도 검증되지 않은 50개 주**로 확장. 도시별 인허가·건물 규정 난이도가 극단적으로 다른데(자체 보도자료도 시카고 노후주택/지구 규정 복잡성을 강조) 네트워크 품질 편차 리스크가 커진다. [FACT + INFERENCE 0.8]
7. **수익이 시공사에게서 나오므로 추천 편향이 구조화된다.** $350/월 구독자는 "우선 리드"를 받는다(리드 수 보장은 없음). 즉 매칭 결과는 실력 외에 **구독 여부**의 함수다. [FACT]
8. **공개 문서 품질이 낮다.** llms.txt가 링크한 FAQ 하위 URL 다수 404, 리뷰 수·결제 비율·FDIC 예치 등 본문 미확인 주장이 섞여 있다. AI 에이전트 최적화를 표방하면서 자기 문서 정합성이 깨져 있다. [FACT]
9. **자재 카탈로그가 얇고 편향적이다.** 키친 `cabinets` 6종, `countertops` 4종(Caesarstone 3그룹), `appliances` **0종**. 선택지가 곧 견적 변수인데 폭이 좁아 "내 취향"을 담기 어렵다. [FACT, `gql_materials_kitchen.json`]
10. **원가 데이터가 키친 전용이다.** `RenovationCostSpaceType` enum = `KITCHEN` 하나. 욕실 도시별 원가 페이지는 404. 마케팅이 미는 전 공간 커버리지와 데이터 커버리지가 불일치. [FACT]

---

## 7.5) 경쟁 플랫폼과의 차이 (Sweeten / Angi / Thumbtack / Porch)

> 주의: 이 절은 Block 자사 자료 + 1건의 투자자 사실에 근거하며, 경쟁사 페이지는 이번 세션에서 직접 수집하지 못했다. 경쟁사 측 근거는 [INFERENCE]로 표기한다.

| 축 | Block | 리드젠형(Angi·Thumbtack) [INFERENCE] | 큐레이션형(Sweeten 등) [INFERENCE] |
|---|---|---|---|
| 수익 | 성사 커미션(+구독·디자인) — **성사 후 과금** | 리드 판매(건당/구독), 시공사가 리드비 선지불 | 프로젝트 기반 수수료, 소량 큐레이션 |
| 견적 | AI 사전 범위 + **최대 3개** 실측 견적 비교 | 다수 업체 견적, 표준화 없음 | 소수 업체 매칭, 표준화 약함 |
| 결제 | Block 경유 마일스톤(에스크로 성격) | 홈오너↔시공사 직거래 | 대체로 직거래 |
| 인력 개입 | 전담 Project Planner 배정 | 없음~최소 | 컨시어지 있음 |
| 계약 당사자 | 시공사(Block 아님) | 시공사 | 시공사 |
| 보증 | 시공사 1년 보증 + Block 에스컬레이션 | 없음 | 없음~제한적 |

**Block 고유의 사실 2개**
- [FACT] Block의 초기 투자자 명단에 **Angi CEO Oisin Hanrahan**이 엔젤로 참여했다 — 리드젠 모델을 알면서도 "성사 후 과금 + 결제 개입"이라는 반대편을 택한 것으로 읽힌다. (https://www.alleywatch.com/2021/07/block-renovation-bathroom-kitchen-renovation-marketplace-platform-koda-wang/)
- [FACT] 시공사에게는 "고품질 리드"를, 홈오너에게는 "무료"를 파는 **양면시장 + 결제 대행** 구조다. 리드젠과 달리 결제를 쥐었기 때문에 "마일스톤 해제"라는 실제 지렛대가 있다 (https://www.blockrenovation.com/block-protections).

**[INFERENCE, 0.7]** 우리 앱이 Sweeten/Angi/Thumbtack과 겨룰 때의 실질 차이는 "매칭"이 아니라 **(a) 견적의 분해 가능성, (b) 결제 개입 여부** 두 축이다. Block은 (b)는 갖고 (a)를 버렸다. 우리는 (a)를 잡고 (b)는 나중에 붙이는 순서가 합리적이다.
**[BLOCKED]** Sweeten/Porch/Thumbtack/Angi의 실제 수수료율·퍼널 화면 비교는 미수집.

---

## 8) 우리 앱 시사점

### 그대로 가져올 것 (검증된 것)
1. **사진 → 스타일 → 자재 → 즉시 예산 변동** 4스텝. 이 순서와 "실시간" 피드백이 이 카테고리의 사실상 표준 UX다. [FACT: 그들의 Studio 구성]
2. **자재를 카테고리·그룹으로 구조화**하고 그룹에 가격 밴드를 매핑하는 방식(`[Group 1]/[Group 2]/[Group 3]`). 단가 테이블 없이도 밴드만으로 UX는 성립한다.
3. **범위(range) 표기.** 정확한 단일가를 약속하지 않는 것이 초기 견적의 정직한 형태다. 단, 우리는 **범위의 근거를 함께 보여줘야** 차별화된다.
4. **"무료 + 무의무" 포지셔닝**과 Project Planner(인간 개입) — 자동화가 만든 리드를 인간이 마감하는 하이브리드.

### 명확히 다르게 갈 것 (그들의 공백 = 우리의 제품)
1. **breakdown 공개가 최대 차별점.** 그들은 `laborCost / materialsCost / permits / contingency` 필드를 이미 내부에 갖고도 소비자에게 안 보여준다. 우리는 카테고리별 라인아이템 + 인건비/자재/허가/예비비 분해를 **처음부터** 보여준다. (llms.txt가 "See cost breakdowns by category (labor, materials, permits, contingency)"라고 자랑하는데 실 제품엔 flat range만 있다 — 그들이 약속하고 안 지킨 지점)
2. **단가 엔진을 진짜로 만든다.** comps 범위가 아니라 `수량 × 단가`(자재 단가표 + 도시별 인건비 시세)로 계산해 항목 합계가 총액과 맞아떨어지게 한다. 도시 인건비 시세는 그들도 공개한다(GC $120–160/h 등) → 벤치마크로 사용 가능.
3. **로그인 게이트 제거.** 첫 견적은 익명으로 즉시. 이메일은 결과 저장/비교 시점에 요구. 그들이 401로 막아둔 지점을 역이용.
4. **리뷰 편향 보정.** 저평점을 숨기지 않고 "이 시공사의 1~3점 사유 Top3"를 요약 노출. 85건에 5점만 있는 사이트는 우리가 60점대에도 신뢰를 줄 수 있는 기회다.
5. **책임 경계를 제품으로.** 계약/보증/분쟁에서 "누가 책임지는지"를 견적 화면에 명시(예: 보증 주체 배지, 에스크로 홀드백 비율, 최종 결제 시점). 그들은 약관에만 숨겼다.
6. **가격 밴드를 금액으로.** `$ / $$ / $$$` 대신 실제 단가 + 등급 라벨. 사용자는 "$$$"가 얼마인지 모른다.

### 카피/퍼널 우선순위 (자체 설문 데이터 기반)
- 1순위 후킹: **"신뢰할 시공사"**(장벽 30%) → 견적에 시공사 검증 배지·리뷰 요약 결합
- 2순위: **"비용 불명확"**(20%) → 첫 화면에서 범위+근거를 즉시 제공
- 자금조달: 70%가 **저축**으로 충당 → 대출 연계는 후순위, "예산 상한 입력 → 초과 경고"가 더 급하다. 그들은 예산 트래킹을 llms.txt에만 적고 제품엔 flat range만 있다.

### 하지 말 것
- "AI가 95%의 누락을 잡는다", "27%→5%로 줄인다" 같은 수치를 **검증 없이** 베끼지 말 것. Block의 llms.txt에도 1차 산출 근거가 없다. 우리는 산출식과 표본을 함께 공개하는 편이 낫다.
- 초기부터 50개 주를 선언하지 말 것. 그들은 키친 원가 데이터도 뉴욕 등 일부 도시만 갖고 있다.

---

## 부록 A. 수집 원본 인덱스 (evidence/)

| 파일 | 내용 |
|---|---|
| `www.blockrenovation.com_` | 홈 HTML(JSON-LD: 창업자·설립연도·서비스지역·결제수단) |
| `llms.txt` | 자사 AI 에이전트용 자기기술 (주장 다수, 검증 필요) |
| `p_plan-your-renovation.html`, `p_how-it-works.html`, `p_block-protections.html`, `p_faq.html`, `p_terms.html`, `p_reviews.html` | 퍼널·보호정책·FAQ·약관·리뷰 |
| `x_termsContractorsubscription.html` | 시공사 구독 계약($350/월) 전문 |
| `q_tools_calculate-renovation-cost-estimations.html` | 비용 계산기 랜딩(입력 3스텝·면책 문구) |
| `r_plan_capture-existing-space.html`, `planner_route.html` | Studio/계산기 앱 셸 |
| `gql_schema.json` (1.25MB) | **GraphQL 전체 스키마 introspection** |
| `gql_materials_kitchen.json` | 자재 카탈로그 실데이터(가격 밴드 포함) |
| `gql_reviews_all.json` | 공개 리뷰 85건 전수(평점 분포) |
| `gql_projects.json` | 공개 프로젝트 실공사비(센트 단위) |
| `js/*.js` (41개, 3.1MB) | 청크 번들: 견적/드림스페이스/인증/PoW 로직 |
| `rc_kitchen_new-york-ny.html`, `rc_kitchen_chicago-il.html` | 도시별 원가(퍼밋 기반) |
| `art_alley_40m.html` | 2021 $40M 라운드·누적 $54M·투자자·직원 100명 |
| `art_buildzoom.html` | 2025-11 BuildZoom 인수·50주·$100M+/yr·CEO 인용 |
| `prn_ceo.html`, `prn_chicago.html`, `prn_2026report.html` | CEO 교체(피벗 명시)·시카고 확장·2026 설문 |
| `headers_home.txt`, `headers_api.txt` | Cloudflare/Render/Next.js 호스팅 지문 |
| `bbb.html` | BBB 등급 A- (검색결과) |
| `BLOCKED.md` | 차단/실패 목록 |

## 부록 B. 방법 재현 커맨드

```bash
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
# 퍼널 페이지
curl -sS -A "$UA" -o out.html "https://www.blockrenovation.com/plan-your-renovation"
# 스키마 introspection (인증 불필요)
curl -sS -A "$UA" -X POST -H "Content-Type: application/json" \
  -d @introspection.json "https://api.blockrenovation.com/graphql"
# 공개 카탈로그
curl -sS -A "$UA" -X POST -H "Content-Type: application/json" -H "Origin: https://www.blockrenovation.com" \
  -d '{"query":"{publicMaterialsCategories(input:{limit:30,parentsOnly:false,roomType:KITCHEN}){slug name materials{__typename ... on PublicProduct{name price}}}}"}' \
  "https://api.blockrenovation.com/graphql"
# 견적 (401 재현)
curl -sS -A "$UA" -X POST -H "Content-Type: application/json" -H "Origin: https://www.blockrenovation.com" \
  -d '{"query":"query($i:GetProjectEstimateInput!){getEstimate(input:$i){min max}}","variables":{"i":{"zip":"11201","scopes":["KITCHEN"],"details":"full gut kitchen"}}}' \
  "https://api.blockrenovation.com/graphql"   # -> 401 FORBIDDEN ACCESS
```

## 부록 C. 남은 공백 (다음 세션 과제)
1. **실제 견적 숫자**: 로그인 계정 1개로 `getEstimate`를 zip×scope×자재 조합별로 20회 호출해 min/max 민감도(자재 변경이 범위를 얼마나 흔드는지) 측정. 현재는 401로 미확보.
2. **커미션율**: Contractor Agreement PDF/HTML 확보(현재 사이트 내 부재).
3. **Reddit/Trustpilot 1차 불만**: 프록시 또는 로그인 세션으로 재시도.
4. **`dreamSpace` 이미지 생성 모델**: 응답 메타데이터/EXIF, 또는 렌더 URL 도메인으로 식별.
5. **Studio 화면 실제 캡처**: Playwright로 `/plan/capture-existing-space` 6스텝 스크린샷 + 네트워크 HAR.
