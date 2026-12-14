# Houzz 디자인·구조 공개 자료 분석 보고서

- 대상: `www.houzz.com` (소비자 사이트), `pro.houzz.com`(Houzz Pro), 모바일 앱
- 열람: 2026-12-13 · curl(browser UA) + Playwright/WebKit(데스크톱 1440·1280·태블릿 768·모바일 390), HTML/CSS/헤더 원본은 `research/houzz/evidence/`
- 표기: **[FACT]** 원본에서 직접 확인 · **[INFER n]** 추론(확신도) · **[확인 불가]** 열람 제한
- 용도: 집주인 사진→AI 시안→항목 견적 앱을 만드는 팀에게 **디자인 문법과 구조를 정리해 주는** 문서. 결론은 "따라 그리기"가 아니라 "무엇을 왜 쓰고 무엇을 버릴지".
- **자료 사용:** Houzz가 공개 열람 가능한 범위에서 제공하는 웹 페이지·공개 스타일 값·공개 메타데이터만 참고했다. 로그인 없이 볼 수 있는 자료만 사용했고, 전체 코드를 복제하지 않았으며 값·화면은 비교·인용 목적이다.

---

## 0. 한 장 요약

1. Houzz는 2026년 **미디어/마켓플레이스에서 "AI 소프트웨어 회사"로 리브랜딩** 중이다. GNB 첫 항목이 `AI Software`이고, 홈 최상단 H2가 *"Powerful AI software for construction and design"* 이다. [FACT] (`evidence/home.html`)
2. 홈페이지는 **프로(Pro) SaaS 퍼널이 1순위**, 집주인용 사진·아이디어는 2순위로 밀렸다. 홈 히어로가 "Make Your Dream Home a Reality" + 즉시 가입 폼이고, 이어서 Pro 기능(3D Floor Plans·Estimates·Takeoffs…)이 나온다. [FACT]
3. **소비자 AI는 소멸하고 Pro로 이동했다.** View in My Room·Visual Match는 404, AI Takeoff/Estimates는 가입+reCAPTCHA 뒤. 소비자향 AI는 프로필 요약뿐이다. [FACT]
4. **소비자 쇼핑은 종료됐다.** `/products`는 "Shop Houzz — No Longer Available", `shop.houzz.com`은 404. [FACT] → 제품 카탈로그·장바구니 UI는 더 이상 참조 대상이 아니다.
5. 디자인 시스템은 **이중 구조**다. 레거시 Bootstrap 계열(`hz-*` 312개 클래스, 그린 `#007562`, radius 3px) 위에 신규 **`hui-*` 컴포넌트 + CSS 변수 토큰 384개**(웜 베이지 중립 스케일, 블랙 액센트, AI 퍼플, Figtree/BlackerPro)가 얹혀 있다. [FACT] (`evidence/css/consumer.css`)
6. 새 토큰 체계는 **성숙한 편**이다. 4pt 간격 스케일, 타입 스케일 12→40px, radius 2/4/8/16/full, 그림자 3단, 모션 100/200/350ms + 표준 easing, 브레이크포인트 480/768/1280/1600. [FACT]
7. 그러나 **런타임 레이아웃은 데스크톱 고정폭**이다. `<meta name="viewport" content="width=1024">`, 모바일 390 뷰포트에서 `scrollWidth≈1031`. [FACT] → 모바일은 앱/별도 경로로 보내는 전략. [INFER 0.8]
8. 시각 언어는 **사진 우선 + 크롬 최소화**다. 카드 라운드 3px, 그림자 거의 없음, 테두리 `#e7e7e7`, 썸네일 `w186-h135` 균일 크롭, 호버 시에만 액션 노출. [FACT]
9. 접근성은 **부분적**이다. 본문 `#222`는 대비 15.9:1로 우수하지만, 보조 텍스트 `#8a8078`(3.86:1)·`#a39e8f`(2.68:1), 오렌지 `#fc6b03`(2.9:1)은 소형 텍스트 기준 AA 미달. [FACT/계산]
10. 아키텍처는 **엔터프라이즈 서비스 메시**다. Envoy/Istio(`x-istio-vs`, `x-envoy-upstream-service-time`), 서명 쿠키(`v`/`hzv`/`_csrf`), `hzcdn` 이미지 서버, 빌드 해시 일 배포, canary 플래그. [FACT] (`evidence/headers_home.txt`)
11. 우리 앱에 주는 교훈: **사진 중심 그리드·절제된 크롬·저장(Ideabook) 패턴은 차용**, 고정폭·거대 GNB·무한스크롤·숨은 로그인 게이트는 **회피**. 견적 데이터가 주인공인 화면에서 Houzz식 "사진이 전부"는 역효과다.

---

## 1. 맥락: 무엇을 보고 있는가

### 1.1 리브랜딩 (2026)

| 관찰 | 원문/근거 |
|---|---|
| GNB 1번 항목이 AI 소프트웨어 | `data-cta="AI Software"` → `pro.houzz.com/pro` |
| 홈 최상단 카피 | "Powerful AI software for construction and design" (`h2`) |
| Pro 기능 나열 | "3D Floor Plans, Project Management, Estimates, Takeoffs, Selections, Invoicing" |
| AI 기능 메뉴 세분화 | "Estimates with AI", "AI Note-Taking", "AI for Construction & Design" |
| CTA 톤 | "Try Free for 30 Days", "Learn More About Houzz Pro" |
| 방문자 헤더 클래스 | `hz-header--visitor`, `hz-header--consumer-rebranding`, `hz-header--new-responsive` |

[INFER 0.85] 매출 축이 광고·리드에서 **Pro 구독 SaaS**로 이동했다. 소비자 사진 라이브러리는 유입·SEO·신뢰 자산으로 남기고, 수익은 Pro로 회수하는 구조.

### 1.2 쇼핑 종료

- `https://www.houzz.com/products` → **"Shop Houzz — No Longer Available"** [FACT]
- `https://shop.houzz.com/` → **404** [FACT]
- [INFER 0.9] 제품 SKU·장바구니·체크아웃 UI는 벤치마크 가치가 낮아졌다. "사진 속 제품 태그 → 구매"는 **외부 제휴/Pro 발주**로 대체된 것으로 보인다. (사진 상세의 상품 태그는 잔존)

---

## 2. 정보구조 (IA)와 홈페이지 모듈

### 2.1 GNB 구조 [FACT, DOM 순서]

```
[로고]  Find Pros ▾   AI Software ▾   Pricing   Ideas ▾        Sign In · Join as a Pro
```

- 드롭다운 템플릿이 목적별로 분리되어 있다: `hui-find-pros-dropdown-template`, `hui-software-dropdown-template`, `hui-ideas-dropdown-template`.
- `Find Pros` 하위: 방·스타일·공종·지역(예: `Bathroom Remodelers`, `Architects & Building Designers`, `ADU`, `Basement Remodeling`).
- `Ideas` 하위: 방(`Bathroom`·`Bedroom`·`Backyard`)·스타일(`Architecture`).
- GNB에 **쇼핑/제품 없음** → 쇼핑 종료와 일치. [FACT]

### 2.2 홈페이지 12개 섹션 [FACT]

1. 히어로: "Make Your Dream Home a Reality" + 이메일/Google 가입
2. Pro 소프트웨어 (3D Floor Plans·Estimates·Takeoffs·Selections·Invoicing) + "Try Free"
3. 지역 프로 찾기 ("Browse Professionals Near You")
4. 로컬 프로에게 문의 ("Contact a Local Professional") — 폼
5. 방별 아이디어 ("Browse Ideas by Room")
6. 최신 스토리 ("Latest Stories")
7. 스타일별 사진 ("Browse Photos by Style")
8. Houzz TV
9. Pro용 신규 도구
10~12. 푸터(COMPANY / BUSINESS SERVICES / GET HELP / CONNECT)

[INFER 0.9] 섹션 순서가 **수익(Pro) → 리드 → 트래픽(사진)** 순이다. 소비자에게는 "무료로 아이디어 보다가 결국 프로/Pro로" 가는 퍼널.

### 2.3 분석 이벤트 taxonomy [FACT]

`data-component`에 `Feed Card Item`·`Primary CTA`·`Tab Item`·`Menu Item`·`Email Signup`이 부여되어 있고, `evt.houzz.com/j/cdp-api/events`로 전송된다. [FACT, 네트워크 캡처] → 컴포넌트 단위 계측이 설계 단계부터 내장된 조직.

---

## 3. 디자인 시스템

> 결론: **신규 토큰은 모범적, 레거시는 부채**. 두 체계가 한 페이지에 공존한다.

### 3.1 토큰 (신규, `consumer.css`)

**중립(웜 베이지) 스케일** — AI/브랜드 전환의 핵심. 회색 대신 베이지.

| 토큰 | 값 | 용도 |
|---|---|---|
| `--color-neutral-beige-100` | `#fbfbf9` | 최하단 배경 |
| `--color-neutral-beige-200` | `#f8f6f2` | hover 배경 |
| `--color-neutral-beige-300` | `#f0eee8` | 3차 배경 |
| `--color-neutral-beige-400` | `#e8e5dc` | 구분선 |
| `--color-neutral-beige-500` | `#dfdace` | 테두리·비활성 |
| `--color-neutral-beige-600` | `#cec7b5` | 비활성 텍스트 |
| `--color-neutral-beige-700` | `#a39e8f` | 보조 텍스트 |
| `--color-neutral-beige-800` | `#727169` | 2차 텍스트 |
| `--color-neutral-beige-900` | `#55544e` | 본문 보조 |
| `--color-neutral-beige-1100` | `#2b2b28` | 최상단 텍스트 |
| `--color-neutral-black` | `#222` | 액센트(버튼 등) |

**팔레트** — blue `#275ee7` · cyan `#16d2df` · green `#4dbc15` · orange `#fc6b03` · pink `#fc5f86` · purple `#6636d9` · red `#f4482a` · yellow `#ffbe28`, 각 shade 4 + tint 5.

**AI 전용** — `--background-houzz-ai-default: var(--palette-purple-tint-4)`, `--color-state-automate-hover: #ddd2f4`. → AI 기능은 퍼플 계열로 코딩된다. [FACT]

**레거시(여전히 광범위)** — 브랜드 그린 `#007562`(64회), `#006353`, 텍스트 `#333`, 보더 `#ccc/#ddd/#e7e7e7`, 경고 `#a94442/#8a6d3b/#3c763d`. [FACT]

### 3.2 타입

| 토큰 | 값 |
|---|---|
| `--font-sans` | `Figtree, system-ui, sans-serif` |
| `--font-serif` | `BlackerPro, Georgia, serif` |
| `--font-size-tiny` | 12px |
| `--font-size-small` | 16px |
| `--font-size-small-plus` | 18px |
| `--font-size-medium` / `medium-plus` | 20px |
| `--font-size-large` | 24px |
| `--font-size-mega` / `mega-plus` | 32px / 40px |

- 레거시: `proxima-nova`·`museo-sans`(Adobe Fonts) + `Houzz-Icon-Glyphs`.
- 실측 line-height: 16/20/24/28/32/36. 본문 16px.
- [INFER 0.8] `BlackerPro`(세리프 디스플레이)는 리브랜딩의 "건축 잡지" 무드, `Figtree`는 UI 본문. 대비가 큰 조합.

### 3.3 공간·형태·모션

| 범주 | 토큰 | 비고 |
|---|---|---|
| 간격 | 4pt 스케일 `--spacing-1..20` (4→80) | 일관됨 |
| 반경 | `--radius-sm 2` / `md 4` / `lg 8` / `xl 16` / `full 9999` | 레거시는 3px 다수(58회) |
| 그림자 | `sm/md/lg/xl/modal/dropdown/raised` (저채도 웜 그레이, `hsla(53,4%,43%,…)`) | 레거시는 거의 없음 |
| 모션 | `duration-fast 100` / `normal 200` / `slow 350`, easing 3종 | 표준적 |
| 브레이크포인트 | 480 / 768 / 1280 / 1600 | `viewport width=1024` 고정과 충돌 |
| z-index | 미토큰화(추정) | [INFER] |

### 3.4 컴포넌트 네이밍

- 신규: `hui-` (Houzz UI) — `hui-btn`, `hui-button--solid`, `hui-pill`, `hui-badge`, `hui-text-*`, `hui-dropdown-menu-item`, `hui-software-dropdown-template`.
- 레거시: `hz-` 312개 — `hz-card`, `hz-badge--sale`, `hz-browse-filter`, `hz-autosuggest`, `hz-chat-timeline`, `hz-br-resultset`.
- [INFER 0.9] 디자인 시스템 팀이 `hui-`로 이관 중이며, 완료 전까지 두 체계가 렌더된다. 신규 작업은 토큰·`hui-`만 쓰는 규칙으로 보인다.

### 3.5 토큰 품질 평가

| 항목 | 평가 |
|---|---|
| 의미 계층(background/border/fg/state) | **우수** — 원시 팔레트와 분리 |
| 간격/타입 스케일 | **우수** |
| 다크 모드 | 부분(`prefers-color-scheme` 흔적) [미확인: 강제 전환 불가] |
| 대비 | **혼재** — 아래 표 |
| 레거시 잔존 | 312개 `hz-` 클래스, 그린/베이지 혼용 |

**대비 계산(WCAG)** — 본문 AA 4.5:1 기준

| 조합 | 비율 | 판정 |
|---|---|---|
| `#222` on `#fff` | 15.91 | AAA |
| `#2b2b28` on `#f8f6f2` | 13.16 | AAA |
| `#55544e` on `#fbfbf9` | 7.33 | AAA |
| `#007562` on `#fff` | 5.64 | AA |
| `#727169` on `#fbfbf9` | 4.73 | AA(경계) |
| `#8a8078` on `#fff` | 3.86 | AA 미달(소형) |
| `#a39e8f` on `#fff` | 2.68 | 미달 |
| `#fc6b03` on `#fff` | 2.90 | 미달 → 배지·필(fill) 전용 |

---

## 4. 레이아웃·그리드·이미지

- 뷰포트: `<meta name="viewport" content="width=1024">` [FACT] → 데스크톱 고정폭 설계. 390px 브라우저에서 `scrollWidth 1031`. [FACT]
- 컨테이너: 1000/1280 구간 미디어쿼리로 폭 제어. [FACT, CSS]
- 사진 썸네일: `st.hzcdn.com/...~<hash>_0005-1-c99f34d-w186-h135-b0-p0.jpg` — `w{width}-h{height}-b{?}-p{?}` 파라미터로 **서버측 크롭·리사이즈**. 그리드가 균일 비율(약 4:3) 유지. [FACT]
- `srcset` 다수, `loading=lazy` 사용. [FACT]
- 호버 시에만 저장/공유/프로 액션 노출, 기본은 사진만. [FACT]
- [INFER 0.85] 균일 크롭 + 최소 크롬 = "사진이 주인공" 원칙. 대신 정보 밀도가 낮아 견적 같은 데이터 화면에는 부적합.

---

## 5. 사진 상세·프로 페이지 (UX 관찰)

사진 상세 [FACT]: 좌측 대형 이미지, 우측/하단에 프로명·지역·리뷰(★2건), `Save`/`Share`, 유사 사진, "View in My Room 3D" 진입. 상단 GNB는 유지.

프로 디렉토리 [FACT]: 카테고리 랜딩("Kitchen & Bathroom Designers Near Me"), "Don't know how to begin? See our Hiring Guide" 보조 링크, 리스트형 프로 카드.

[INFER 0.8] 두 화면 모두 **의사결정 정보(가격·일정·견적)** 가 아니라 **영감·신뢰(사진·리뷰)** 를 판다. Houzz의 빈틈이 여기다: 사진에서 멈추고 견적으로 넘어가는 구조가 없다.

---

## 5.5 제품·수익화 — 소비자 AI의 소멸

### AI 기능 판정 [FACT]

| 기능 | 표면 | 판정 |
|---|---|---|
| AI 프로필 요약(Profile Summary·Clients Like Most·Things to Know) | 프로 프로필, 무로그인 | **유일한 소비자향 실사용 AI.** 리뷰 원문과 동시 노출, "automatically generated" 고지 |
| AI 3D Floor Plans·Takeoff·Estimates·AI Note-Taking | Houzz Pro, 가입+reCAPTCHA | 전부 게이트. 무로그인 샌드박스 없음 |
| LiDAR Room Scan → Estimate | Pro 모바일 앱 전용 | 웹 없음 |
| View in My Room 3D·Visual Match·Room Board | 구 Shop 표면 | **사실상 소멸.** `/view-in-my-room`·`/visual-match`·`/room-boards` 404, 사진 DOM에 제품 태그 문자열 0 |

[INFER 0.9] 소비자는 "영감"만, AI 실행은 공급자에게 판다. 우리 앱의 "무로그인 사진→시안→견적"은 Houzz가 비워둔 자리다.

### 가격 은닉 [FACT]

- 카드에 금액 미렌더. $249는 DOM `data-extra-info`에만. FAQ "How much does it cost?" 답변에 숫자 0개.
- 실제 값: Design $0(30일)→$99/mo, Pro $249, 추가 좌석 $50~60/user/mo, Teams·Enterprise 비공개("Let's Talk"), 3D 월 415회 fair use.
- 리뷰 체감은 "$400/월" — 표시가와 청구 총액의 괴리, 12개월 약정 미고지가 Pro 앱 1★ 73%의 주 원인.
- "Houzz Protect" 공개 페이지 없음(여러 경로 404/503). 신뢰는 Best of Houzz·Verified Hires·Pay Online 배지로 대체.

### 앱 [FACT]

소비자 iOS 4.84/325,449, 250.7MB, 부제 "Remodeling Ideas & Local Pros", Play 4.6/403K/10M+/"Contains ads". Pro 앱 2.9/1.45K(최근 붕괴). 리뷰 테마: 쇼핑 상실 74·가격 55·계정 강요 46·리드 불만 64·AI 불신 60.

### 게이트의 위치는 교과서적 [FACT]

조회·필터·프로 열람은 무로그인. 계정은 **저장 1곳**에서만 요구하고, URL에 `u=<복귀>&s=viewSpace&t=201&m=41`로 의도·복귀·실험코드를 전달한다. 문의는 하드 로그인벽이 아니라 "유형→시기→예산(전부 Optional)" 칩 3단 후 연락처, "클릭 시 계정 생성". [INFER 0.9] 가치 지점 게이팅의 좋은 예 — 우리는 저장·견적 요청에만 게이트하고 `returnTo`를 쓰되, AI 실행은 무로그인으로 앞당긴다.

---

## 6. 아키텍처 (관찰)

| 레이어 | 근거 | 해석 |
|---|---|---|
| 엣지 | `x-istio-vs: jukwaa-vs-delegate`, `x-envoy-upstream-service-time`, `hz-serverid: ...-kms4b` | Istio/Envoy 서비스 메시, K8s 파드 네이밍 [FACT] |
| CDN | `sk.hzcdn.com`(정적), `st.hzcdn.com`(이미지 트랜스폼) | 분리된 정적/이미지 인프라 [FACT] |
| 빌드 | `20261210102843`, `consumer_5fa4b4a5…` 해시 | 일 단위 배포·콘텐츠 해시 캐시버스팅 [FACT] |
| 쿠키 | `v`, `hzv`, `hzmgcan`, `vct=en-US-…`, `_csrf` | 방문자 ID·마케팅 캠페인·CSRF·로캘 [FACT] |
| 렌더 | 943KB SSR HTML, `emoji`/React 마커 일부, 번들 다수 | 서버 렌더 + 하이드레이션, SEO 우선 [FACT/INFER 0.8] |
| 계측 | `evt.houzz.com/j/cdp-api/events` | 자체 CDP 이벤트 수집 [FACT] |
| 보안 | CSP `frame-ancestors 'self'`, `x-content-type-options`, `x-xss-protection` | 기본 헤더 존재, 강한 CSP는 아님 [FACT] |
| 봇 | Playwright/WebKit 정상 통과(챌린지 없음), curl도 200 | 공개 크롤 허용적 [FACT] |

성능 관찰: 홈 HTML 943KB(인라인 데이터·SVG 포함), CSS 2개(레거시 테마 185KB + 번들 519KB), 이미지 다수. [FACT] 모바일 체감은 앱이 담당.

---

## 7. 우리 앱에 적용: 차용 8 / 회피 8

### 차용

1. **사진 우선 그리드** — 시공 전/후·시안 A/B/C를 균일 크롭으로. 단, 각 카드에 **금액 델타**를 붙여 정보 밀도를 보강.
2. **절제된 크롬** — 라운드 4~8px, 그림자 최소, 테두리 1px. 견적 화면에서도 과한 장식 금지.
3. **저장(Ideabook) → 프로젝트 전환** — 하트 저장을 "이 시안으로 견적"으로 바로 연결.
4. **웜 베이지 중립 + 블랙 액센트** — 흰 배경의 차가움 완화, 데이터 가독성 유지.
5. **세리프 디스플레이 + 산세리프 UI** — 마케팅/표지에만 세리프.
6. **토큰 의미 계층** — background/border/fg/state 분리, 원시 팔레트 직접 사용 금지.
7. **모션 100/200/350ms + 표준 easing** — 시트·배지 전환에 동일 토큰.
8. **컴포넌트 단위 계측(`data-component`)** — 견적 퍼널 이탈 지점 측정.

### 회피

1. **고정 1024 뷰포트** — 우리는 390/768/1280 반응형. 견적은 모바일 1열.
2. **거대 GNB 드롭다운 3단** — 촬영·견적 흐름에선 GNB를 숨기고 상단 진행률만.
3. **무한스크롤** — 견적 라인은 페이지네이션/접기. 합계가 항상 보여야 함.
4. **숨은 로그인 게이트** — 첫 시안·요약 견적은 무로그인.
5. **사진이 전부인 상세** — 사진 아래 항상 금액·신뢰도·근거.
6. **저대비 보조 텍스트(#a39e8f, 2.68:1)** — 보조라도 4.5:1 확보.
7. **그린/베이지/블랙 3중 브랜드 혼용** — 우리는 테라코타 1색 + 중립만.
8. **쇼핑형 SKU 카탈로그 지향** — 우리는 "이 집 기준 단가"가 먼저, 카탈로그는 보조.

---

## 8. 방법·한계

- 열람: 2026-12-13, 공개 페이지만. 로그인 후 화면(아이디어북 저장, 프로 문의, Pro 대시보드)은 **[미확인]**.
- `shop.houzz.com` 404, `/products` 종료 페이지 — 쇼핑 UI 판단 불가.
- 동적 A/B로 모듈 순서가 달라질 수 있다. [INFER]
- 스타일 값은 공개된 범위에서 인용했고, 전체 CSS를 복제한 것은 아님.
- 모바일 앱은 별도 조사(`research/houzz/product/APP-STORE.md`).

## 부록

- 원본: `research/houzz/evidence/` (HTML·헤더·CSS·스크린샷)
- 디자인 토큰 기계 판독본: `research/houzz/design/tokens.json` (팀 산출)
- 제품 여정: `research/houzz/product/JOURNEY.md`
- 아키텍처 상세: `research/houzz/architecture/ARCHITECTURE.md`
- 우리 앱 적용 스펙: `deliverables/houzz-report/spec/`

*작성 2026-12-13 · Lead · FACT/INFER 구분 · 금액·수치는 관찰 시점 기준*
