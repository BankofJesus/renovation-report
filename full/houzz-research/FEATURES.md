# Houzz AI / AR 기능 실측 — 무엇이 실제로 돌아가고, 무엇이 마케팅 문구인가

> 실측일 2026-12-13 (US/en). 환경·차단 기록은 `JOURNEY.md` 부록 A/B.
> 원칙: **관찰한 것 / 마케팅 카피만 있는 것 / 아예 없는 것**을 분리한다. 모든 판정에 URL 또는 스크린샷을 붙인다.

---

## 0. 요약표

| # | 기능 | 표면 | 로그인 없이 관찰 가능한가 | 실제로 "동작"하는가 | 판정 |
|---|------|------|--------------------------|--------------------|------|
| F1 | **AI 생성 프로필 요약** ("Profile Summary", "Clients Like Most", "Things to Know") | 소비자 프로 프로필 | **예** — 로그인 없이 완성된 AI 출력이 렌더됨 | **예** (텍스트 생성 결과 확인) | **실사용 중인 유일한 소비자향 AI** |
| F2 | **AI 3D Floor Plans** (2D 도면→3D, 2D 제품 이미지→3D, AR 투어) | Houzz Pro 웹 | 마케팅 페이지만 / 도구 실행은 불가 | 마케팅 페이지 + 스토어 설명 | **게이트된 Pro 기능** |
| F3 | **AI Room Scan → Estimate** (LiDAR/카메라) | Houzz Pro 모바일 앱 | 불가(앱 설치 필요) | 앱 전용 | **모바일 전용, 웹 없음** |
| F4 | **AI Takeoff** (도면 판독→면적/길이/수량) | Houzz Pro 웹 | 마케팅 페이지 | 게이트 | **게이트된 Pro 기능** |
| F5 | **AI Estimates** (프롬프트/음성→견적 초안) | Houzz Pro 웹·앱 | 마케팅 페이지 | 게이트 | **게이트된 Pro 기능** |
| F6 | **AI Note-Taking / AI Assistant / AI Client Updates** | Houzz Pro | 마케팅 페이지 | 게이트 | **게이트된 Pro 기능** |
| F7 | **"View in My Room 3D"** (소비자: 제품을 내 방 사진에 배치) | 구 Houzz Shop → 현재 부재 | **부재 확인** | 웹 표면 없음 | **2026년 사실상 소멸(웹 기준)** |
| F8 | **Visual Match** (사진→유사 제품) | 소비자 웹·앱 | 부재 | 표면 없음 | **웹에 진입점 없음** |
| F9 | Room Boards / Mood Boards | Pro는 Mood Boards로 존재, 소비자 "Room Board"는 부재 | — | Pro 게이트 | **Pro로 흡수** |

**핵심 발견: Houzz의 AI는 소비자 쪽에서 거의 사라지고 공급자(Pro) 쪽으로 전부 이동했다.** 소비자가 로그인 없이 만날 수 있는 AI는 프로필 요약문 하나이며, AR/3D는 "Pro를 사야 쓰는 것"이 되었다.

---

## F1. AI 생성 프로필 요약 — 실측 성공 (소비자향 유일)

**URL:** `https://www.houzz.com/professionals/interior-designers-and-decorators/soko-design-pfvwus-pf~1168091197` (`shots/15_pro_profile.png`)

로그인 없이 프로필을 열면 상단 "About Us" 아래에 다음이 자동 렌더된다.

- `Profile Summary` — 3문장 요약. 예: "Soko Design is a Long Beach-based residential interior design firm specializing in modern spaces with functional everyday layouts…"
- `Clients Like Most` — 리뷰에서 추출한 장점 3개: "Balanced family needs with stylish functionality" / "Worked seamlessly with builders and workers" / "Completed bathroom remodels within budget"
- `Things to Know` — "Offers initial online consultations with no obligation"
- **자기 고지 문구(그대로):** "This summary was automatically generated from this pro's business description, projects, reviews, and credentials."

**관찰 포인트**
- 입력 = 비즈니스 소개 + 프로젝트 + 리뷰 + 자격. 출력 = 3블록. **가공 없이 신뢰 판단에 바로 쓰이는 위치**에 놓였다(접힘 없음).
- 리뷰 원문과 요약이 같은 화면에 공존해 **검증 가능**(요약이 리뷰로 역추적됨).
- 고지 문구가 있으나 "AI"라는 단어는 쓰지 않는다("automatically generated"). 소비자에게 AI 티를 내지 않는 톤.
- 부작용: 요약이 "13x Best of Houzz winner" 같은 배지와 나란히 놓여 **수상 실적의 권위를 요약문이 증폭**한다. 즉 AI가 마케팅 카피로 기능한다.

**우리 제품 시사:** 견적서/시공사 프로필에 그대로 이식 가능. 단, 리뷰 원문이 없으면 요약이 광고가 되므로 **"요약 ↔ 근거 원문" 동시 노출**을 규칙으로 가져가야 한다.

---

## F2/F3. AI 3D Floor Plans & Room Scan — 게이트 실측

**URL:** `https://pro.houzz.com/for-pros/feature-3d-floor-plan` (`shots/35_p_3dfloorplan.png`), 허브 `https://pro.houzz.com/for-pros/software-ai-ar-tools` (`shots/34_pro_ai_ar_tools.png`)

페이지가 명시하는 동작:
- "Use AI to turn 2D plans into interactive 3D Floor Plans then customize designs"
- "Turn 2D product images into interactive 3D models"
- "Generate and share lifelike, photorealistic renders"
- "AR tours that make upselling effortless"
- ROOM SCANNER: "Grab our 3D room design app and use your phone's (or tablet's) camera… **Rotate your device 360° to capture dimensions** · **Scan even quicker with LiDAR-equipped devices** · Review your new 3D Floor Plan's basic layout"
- "3D ROOM SCAN TO ESTIMATE — Walk In, Scan, Walk Out With an Estimate"

**게이트 실측:** "Start Free Trial" 클릭 → `https://www.houzz.com/signup/ps=1/t=810/m=1014/u=<복귀URL>/s=SG91enpQcm9DTVNMYW5kaW5n` 로 이동. 화면 제목 **"Houzz Pro: Create an Account to Start Your Free Trial"**, Email/Password + Google + **"Please check the checkbox to continue:"**(reCAPTCHA v2) (`shots/45_trial_signup_gate.png`).
→ **플랜 파라미터(ps=1)까지 URL에 실려** 가입 직후 유료 플랜 퍼널로 이어지는 구조.

**제약(문서 근거):** 가격 페이지 각주 "**Fair use limit of 415 3D model conversions per month** applies. Additional model conversions are available at no extra charge" (`https://www.houzz.com/houzz-pro/pricing`). 즉 3D 변환은 **월 415회 상한**이 있는 종량성 자원이다.

**웹에서 직접 실행 불가:** 공개 2D→3D 업로드 데모는 없다. `/design`(`https://www.houzz.com/design`, 200)은 "TRY IT FOR FREE — Impress and win more clients with a 3D view" 랜딩일 뿐, 업로드 UI 없음.

**실사용자 평(앱 리뷰, `APP-STORE.md` 원자료):**
- 부정: "the scanning is not accurate within a couple inches up to several feet. Drawings are not detailed… Not worth it" (1★, 2026-05-18)
- 긍정: "Included 3d floor plan scanner saves time during consultation" (5★, 2024-09-27) / "The 3D scanning is the first thing that stood out to me… I landed several jobs just because I had that tool" (3D 페이지 인용)

**판정:** 기능은 실재하나 **정확도 리스크가 리뷰에 반복 등장**한다. 마케팅의 "client-winning"과 실사용 "수 인치~수 피트 오차"가 공존.

---

## F4. AI Takeoff — 실측(페이지) + 게이트

**URL:** `https://pro.houzz.com/for-pros/takeoff` (`shots/36_p_takeoff.png`)

명시 동작: "Upload floor plans and Houzz AI will measure them for you" / "letting it **read your plans and deliver area, length, and count measurements** in a flash" / "convert it all into an Estimate in a few clicks".
**번들 조건:** Takeoffs는 **Teams 플랜 이상**("Everything in Pro, Plus: Takeoffs, Budget Management, Bid Management…", `https://www.houzz.com/houzz-pro/pricing`).
**리뷰:** "For basic functionality like change orders or takeoff you're gonna need to most expensive $400 a month package. Also you'll be trapped in the package for a full year" (1★, 2025-05-26) — 페이지 가격(Pro $249, Teams 문의)과 사용자가 체감한 $400 사이에 **괴리**가 있다.

**게이트:** 동일 `/signup` 퍼널(계정 필수). 로그인 없이 도면 업로드 체험 불가.

---

## F5/F6. AI Estimates · Note-Taking · Assistant — 카피 실측

- **AI Estimates** (`/for-pros/feature-estimates`): "Just tell Houzz AI a little about your project and you'll get a fully formatted doc complete with labor, materials, and totals for each" · "Generate first-draft Estimates with voice or text prompts" · "**2.5x Faster With AI***"(각주 있는 마케팅 수치) — `shots/37_p_estimates.png`
- **AI Note-Taking** (`/for-pros/feature-ai-note-taking`, 허브 내 서술): "Record calls and in-person meetings and Houzz AI will transcribe, summarize, and suggest next steps — **no extra hardware or subscription required**"
- **AI Assistant** (허브): "Ask project questions, find financial info, draft documents…" · **AI Client Updates**: 주간 요약 자동 초안 · **Mobile AI**: "talk to the Houzz AI on our app to draft financial files"
- **AI 한계 고지:** 이들 페이지 어디에도 "AI가 틀릴 수 있다"는 고지는 없다. 2.5x에는 `*`가 붙지만 본문에 산식은 없다.

---

## F7. "View in My Room 3D" — **웹에서 소멸 (부재 실측)**

기대와 달리, 2026-12 현재 소비자 웹에서 "View in My Room"은 **찾을 수 없다**. 근거를 순서대로:

1. **URL 404:** `https://www.houzz.com/view-in-my-room` → "Page Not Found" (4421 bytes 404 템플릿), `https://www.houzz.com/myroom` → 404, `https://www.houzz.com/3d` → 사진 검색 결과일 뿐(3D 도구 아님), `https://www.houzz.com/shop` → **403 Forbidden (Cloudflare)**.
2. **상품 판매 자체가 종료:** `https://www.houzz.com/products` → 본문 그대로 **"Purchasing on Shop Houzz, operated by Cart.com, is no longer available."** (스크린샷 없음, 텍스트 1,012 bytes). Help Center 문서 `ShopHouzz`(id 000005748, Last Modified **2026-05-14**)도 동일 문구. → 제품 태그·"내 방에 배치"의 모체인 Shop이 죽었으므로 인룸 기능도 함께 내려간 것으로 정합.
3. **사진 상세 DOM 검사:** `armonk…` 사진 페이지 HTML에서 `View in My Room`·`in My Room`·`Shop the look`·`Products`·`Visual Match` 문자열 **전부 false**(`3D`만 true, 그마저 GNB의 Pro 홍보). `shots/18_lightbox_detail_anatomy.png`에 제품 태그 라인 없음.
4. **도움말 검색 무응답:** `https://help.houzz.com/s/global-search/view%20in%20my%20room` → 15+ 결과지만 제목에 "View in My Room"이 있는 문서 0건(최상위가 2019년 "How do I view my projects…"). `.../view%20in%20my%20room%203D`도 동일 — **문서화 중단**.
5. **그래도 앱에는 흔적:** 사용자 리뷰가 기능의 존재와 고장을 증언한다 — "when I try to go into the **View In My Room project**, it's blank" (2★, 2022-12) / "I downloaded so I could **preview flooring in an AR viewer**, but could not find any flooring in the app that supported [it]" (2★, 2023-03).
   ※ 앱 실행 검증은 미실시(부록 B).

**판정:** 기능은 "없어진 것이 아니라 **아무도 안내하지 않는 유령 기능**"이 되었다. 앱에 잔존하되 스토어 설명(2026-12 현재)에도 "View in My Room" 문구가 없고(released description 전체 검사), 웹·도움말·GNB 어디에도 진입점이 없다.

> 검증 한계 명시: 앱 내부 화면은 직접 확인하지 못했다. "앱에 잔존"은 리뷰 증언 기반이며 단정하지 않는다.

---

## F8. Visual Match / F9. Room Boards — 진입점 부재

- `https://www.houzz.com/visual-match` → **404**. 사진 그리드에 카메라·이미지 업로드 아이콘 없음(검색 input은 `placeholder="Search Houzz"` 하나, `shots/50_mobile_grid.png` 모바일도 동일). 유일한 유사성 장치는 **텍스트 필터 + "Similar Ideas" 캐러셀**(알고리즘 유사도지만 사용자가 사진을 넣는 방식이 아님).
- Help Center `visually similar` 검색 → 개인정보/촬영 가이드 문서만, 기능 문서 없음.
- "Room Board" 명칭은 소비자 웹에서 부재(`/room-boards`, `/roomboards` 모두 404). 인접 개념은 Pro의 **Mood Board**(`/for-pros/feature-mood-board`, 게이트)와 **Selections**(`/for-pros/feature-selections`, 게이트)로, **"보드"는 공급자 도구로만 존재**한다.
- 참고: Pro Clipper(`/for-pros/feature-clipper`)는 "Capture all product info—images, specs, and install guides—with a single click or URL copy-and-paste" — **제품 태깅은 사람이 하고 AI는 자동수집**하는 쪽으로 이동.

---

## 4. AI/AR 기능의 게이트·가격 구조 요약

| 기능 | 무료 플랜 포함 | 포함 플랜 | 근거 |
|------|----------------|-----------|------|
| AI 프로필 요약 | (소비자 무료 열람) | — | 실측 |
| 3D Floor Plans / 3D 렌더 | Free 플랜에 "3D Floor Planner" 포함 표기 | Free·Design·Pro·Teams·Enterprise | `/houzz-pro/pricing`, `/houzz-pro/interior-design-software-pricing` |
| 3D 변환 상한 | — | **월 415회 fair use** | `/houzz-pro/pricing` 각주 1 |
| AI Takeoffs | ✗ | **Teams 이상**(Pro 목록에 없음) | `/houzz-pro/pricing` |
| AI Estimates / Note-Taking / Assistant | 부분(Estimates는 Pro 목록), Note-Taking은 Teams 이상 | — | 동일 페이지 |
| Room Scan | 앱 필요 | — | `/for-pros/feature-3d-floor-plan` |
| 소비자 AR/인룸 | ✗ (표면 없음) | — | F7 |

---

## 5. 실측 결론 (우리 제품 관점)

1. **AI는 "관리"에 붙고 "시안"에서 빠졌다.** Houzz AI는 견적·측량·노트·요약(업무 자동화)에 집중하고, 소비자가 기대하는 "내 방에 넣어보기"는 표면에서 사라졌다. 사진→시안 앱이라면 **인룸/시각화를 1급으로 두는 것 자체가 차별화**가 된다.
2. **게이트는 계정 하나로 통일돼 있다.** 모든 AI는 `/signup?ps=1`로 수렴하고, 그 앞에 reCAPTCHA가 있다. 체험(샌드박스) 없이 가입부터 요구하는 것은 **AI 신뢰 형성에 불리**하다.
3. **AI 출력의 검증 장치가 우수하다**(F1: 요약↔리뷰 원문 동시 노출). 이건 그대로 베낄 만하다.
4. **정확도 리스크를 카피가 덮는다**(2.5x, client-winning, "no extra hardware"). 리뷰에는 오차 불만이 남아 있다 — 우리는 **정확도 고지(오차 범위)를 제품 UI에 넣는 것**이 좋다.
