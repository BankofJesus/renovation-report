# Houzz — 실제 소비자 여정 실측 (2026-12-13, US/en)

> 방법: Playwright WebKit 2370 (macOS 26, Safari 17 UA), 1440×1000 데스크톱 + 390×844 모바일 뷰포트. 모든 관찰은 실제 렌더된 DOM/텍스트 기준. Cloudflare가 `curl`을 `Client Challenge`(3,038 bytes)로 막아서 `curl` HTML 검증은 실패, 브라우저 렌더만 신뢰했다(§부록 A).
> 모든 인용 URL은 실측 시점의 주소 그대로. 스크린샷은 `shots/` 참조.
> 계정 생성은 reCAPTCHA v2 체크박스가 자동화에서 통과되지 않아 로그인 "이후" 화면은 일부 미확인(§부록 B).

---

## 0. 한 줄 결론

Houzz의 소비자 여정은 **"사진 그라인드 → 저장 게이트 → 프로 문의"** 로 조여져 있다. 탐색(사진/아티클/프로 검색)은 로그인 없이 전부 열려 있지만, **가치가 발생하는 두 지점(저장, 문의)에서 계정을 요구**하고, 그 사이에 Ideabook·3D·제품 태그 같은 "시안(試案)" 레이어가 2026년 들어 대폭 얇아졌다. 우리 제품(사진→시안→견적) 관점에서 Houzz는 **탐색 퍼널의 교과서이자, 시안 레이어의 반면교사**다.

---

## 1. 여정 단계표 (9단계)

| # | 단계 | 실제 URL | 로그인 | 핵심 UI / 전환 장치 | 스크린샷 |
|---|------|----------|--------|---------------------|----------|
| 1 | 홈 | `https://www.houzz.com/` | 불필요 | 상단 GNB 6개(Find Pros / AI Software / Pricing / Ideas / Sign In / Join as a Pro), 모바일웹 상단에 **앱 설치 배너**(★★★★★ 300K Reviews · "Open in App"/"Not now") | `01_home_desktop.png`, `02_home_mobile.png` |
| 2 | 사진/아이디어 검색 | `https://www.houzz.com/photos/kitchen-ideas-and-designs-phbr0-bp~t_709` | 불필요 | 좌측 17개 패싯 필터(Style·Color·Size·Cabinet Finish·Counter Color·Counter Material·Backsplash Color·Floor Material·Number of Islands·Layout·Type·Sink·Cabinet Style·Appliance Finish·Backsplash Material·Floor Color·Ceiling Design), 예산, 정렬 기본값 "Popular Today", 총량 문구 "1 – 20 of 12,114,876 photos", 카드마다 **Save Photo** 오버레이 | `03_photos_kitchen_grid.png`, `04_photo_card_hover.png`, `05_filters_open.png`, `50_mobile_grid.png`, `51_mobile_grid_scroll.png` |
| 3 | 사진 상세(라이트박스) | `https://www.houzz.com/photos/armonk-residence-transitional-kitchen-new-york-phvw-vp~11897360` | 불필요 | 사진 상세가 곧 풀스크린 라이트박스(`.hui-lightbox`, `__image-actions`/`__counter`/`__nav --prev/--next`/`__sidebar`/`__sidebar-previews`/`__below`). 액션: **Save, Share**, 카운터, 전/후 이동, 우측 사이드바에 시공 프로 카드(★5.0 · 2 Reviews · Pleasantville, NY · **View Profile · Send Message**), 하단 "Similar Ideas"/"Other Photos in (프로젝트)"/질문 11건/댓글/“What Houzzers are commenting on” | `06_photo_detail.png`, `07_lightbox.png`, `18_lightbox_detail_anatomy.png`, `52_mobile_photo_detail.png` |
| 4 | 사진 저장 → **계정 게이트** | Save 클릭 → `https://www.houzz.com/signup/t=201/m=41/u=<원래사진>/s=viewSpace` | **필수** | 모달 카피 **"Sign up to unlock the full picture"** + Email/Password + "Continue with Google" + Facebook, 하단 "Already have an account? Sign in". 풀페이지 가입으로 이동하며 URL에 복귀 경로(`u=`)와 의도(`s=viewSpace`)를 실어 보냄 | `08_save_login_gate.png`, `22_signup_page.png`, `23_signup_filled.png` |
| 5 | 가입 2단계(역할) | 동일 `/signup` | 필수 | "Which describes you best?" — **Homeowner / Professional** 2택. Professional 선택 시 Houzz Pro 퍼널로 분기 | `25_signup_role_step.png`, `26_signup_role_selected.png` |
| 6 | Ideabook | `https://www.houzz.com/ideabooks` | 열람 불필요 / 개인 보관함은 로그인 | ⚠️ `/ideabooks`는 이제 **에디토리얼 매거진**("Houzz Magazine: Tips From the Experts")이다. 사용자 보관함 진입점은 GNB "Ideas"가 아니라 계정 메뉴 쪽으로 이동. `/ideabooks/research`는 리서치 리포트 목록 | `10_ideabooks_research.png`, `11_ideabooks_magazine.png`, `29_public_ideabook.png` |
| 7 | 프로 찾기 | `https://www.houzz.com/professionals/interior-designer/probr0-bo~t_11785` ("Best 15 Interior Designers & House Decorators Near Me") | 불필요 | 상단 **매치 위저드**: "Answer questions about your project / Get connected with pros for free" + **Get Started**, 프로젝트 유형 칩 16개(Space Planning, Living Room Design, Color Consulting…), 위치/반경 50mi, "Responds Quickly"·"Hired on Houzz" 배지 필터, 카드에 ★·리뷰수·**Send Message**·"Sponsored" 표기. 푸터 카피: 1,499 local pros · 325,046 projects · 1M+ reviews | `12_pros_directory.png`, `12c_pros_cards.png`, `13_match_wizard_1.png`, `56_no_area_pros.png` |
| 8 | 프로 프로필 | `https://www.houzz.com/professionals/interior-designers-and-decorators/soko-design-pfvwus-pf~1168091197` | 불필요 | 탭 구조(About Us/Projects/Business/Services/Areas/Credentials/Reviews/FAQs/Ideabooks), **AI 자동 생성 "Profile Summary"**(+ "Clients Like Most", "Things to Know"), 배지 13x Best of Houzz·Responds Quickly·Pay Online, 리뷰 10건 정렬/Helpful 투표, 프로필 공유 URL 복사, 우측 하단 **Send Message** | `15_pro_profile.png`, `16_contact_form.png` |
| 9 | 견적/상담 요청 | 같은 프로필의 Send Message → 모달(`hz-contact-pro-modal--guided-intake`) | 필수(전송 시 계정 생성) | 3단계 **가이드 인테이크**(전부 Optional: 프로젝트 유형 → 착수 시기 "As soon as possible/1-3 months/3-6 months/6+ months/Just exploring" → 예산 "Under $25K/$25K-$75K/$75K-$150K/$150K+/Not sure yet") → 연락처(Name, Email, US(+1) 전화, 프로젝트 zip, Message, "Save this message to reuse with other pros") + **"By clicking Send you're creating a Houzz account"** | `17_intake_step1.png`, `17b_intake_step2.png`, `17c_intake_step3.png`, `16_contact_modal.png` |
| (10) | 시공 | 웹에는 계약/일정/결제 화면 없음 | — | 계약·변경·결제는 Houzz Pro(공급자측) 제품과 오프라인 계약으로 이관. 소비자 웹에서 프로젝트 트래킹 표면은 확인되지 않음 | — |

### 여정의 실제 형태 (중요)

- **2 → 3 → 4가 한 화면 흐름으로 붙어 있다.** 사진 상세가 라이트박스이므로, 그리드에서 사진을 누르면 탭 이동 없이 곧바로 "저장 유도" 상태가 된다. 즉 **탐색 3클릭 이내에 가입 게이트**가 있다.
- **게이트는 "저장" 한 곳에만 있다.** 조회·필터·프로 열람·리뷰 열람은 전부 열려 있다. Houzz는 가치를 확인한 뒤에만 계정을 요구하는데, 그 "가치"의 정의가 **저장(ideabook)** 이다.
- **문의 게이트는 더 정교하다.** 모달이 먼저 프로젝트 유형/시기/예산을 캐묻고 연락처를 받는다. 로그인 벽이 아니라 **"폼 제출 = 계정 생성"** 방식이라 마찰이 낮고, 동시에 리드 품질(예산대·시기)을 확보한다.

---

## 2. 단계별 전환 장치 분석

### 2.1 홈 — 목적지가 3개뿐인 GNB
`01_home_desktop.png`. GNB는 **Find Pros(수요) / AI Software(공급) / Pricing(공급 과금) / Ideas(탐색)** 로 갈라진다. 소비자용 상품(사진·매거진)과 B2B 상품(Pro)이 한 GNB에 섞여 있고, "Pricing"이 1급 메뉴다 — **소비자 트래픽을 Pro 구독 퍼널로 흘리는 구조**가 내비게이션 레벨에서 이미 선언돼 있다.
모바일웹은 진입 즉시 앱 설치 배너(★ 300K Reviews)를 띄운다(`02_home_mobile.png`). 웹 유지 대신 앱으로 유도하되 "Not now"로 닫힌다.

### 2.2 사진 그리드 — 필터 과잉과 총량 자랑
`03`·`05`·`50`. 필터 17종은 **전문가용 어휘**(Cabinet Finish, Counter Material, Backsplash Material)이고 상단에 "All Filters"로 접힌다. 총량 문구 "12,114,876 photos"가 스크롤 최상단에 고정 노출되어 **무한 공급 신호**로 작동한다. 카드 호버 시 Save Photo·프로명·캡션이 오버레이된다(`04`).
웹 그리드에는 **이미지로 검색(카메라)·"Visually similar" 진입점이 없다** — 텍스트 검색창(`/query/<term>`)과 카테고리 슬러그뿐이다.

### 2.3 사진 상세 — 라이트박스가 상세페이지다
`18_lightbox_detail_anatomy.png`. 라이트박스는 닫기/카운터/전후 이동까지 갖춘 **풀스크린 뷰어**이고, 우측 사이드바가 곧 프로 영업 카드(평점·리뷰수·위치·View Profile·Send Message)다. 사진 한 장이 **프로 문의로 가는 광고판**이며, 동시에 하단에 "Similar Ideas"·관련 프로·질문 11건으로 체류를 늘린다. "3D" 문자열은 페이지 내내 등장하지만 전부 GNB의 **Houzz Pro 3D Floor Plans 홍보**이고, 사진 자체의 3D/AR 뷰어는 없다.

### 2.4 저장 게이트 — 카피와 의도 추적
`08`. 모달 카피 "Sign up to unlock the full picture"는 **저장을 "전체 그림 보기"로 프레이밍**해 저장 행위에 정보 가치를 얹는다. 확인 버튼을 누르면 `/signup` 풀페이지로 보내며 `u=`(복귀 URL) `t=201` `m=41` `s=viewSpace`(의도 코드)를 붙인다. **가입 스텝에서 의도가 유실되지 않는 계측 구조**다.
가입 폼은 reCAPTCHA v2 체크박스를 요구한다(`25_signup_captcha.png`, 문구 "Please check the checkbox to continue:"). 자동화 환경에서 체크가 통과되지 않아 **가입 완료 이후 화면은 미확인**(부록 B).

### 2.5 Ideabook — 명칭과 실체의 괴리
`11`. `/ideabooks`의 H1은 "Houzz Magazine: Tips From the Experts"다. 즉 **"Ideabook"이라는 사용자 저장함은 GNB 1급 목적지에서 내려왔고, 그 자리를 콘텐츠가 차지**했다. 사용자가 저장한 ideabook은 (a) 사진 상세의 댓글 영역 "jekwon added this to jekwon's ideas" 같은 소셜 프루프로만 노출되고, (b) 열람은 로그인 계정 메뉴를 거친다.

### 2.6 프로 찾기 — 무료 매치 위저드
`13`. 디렉터리 상단에 "Get connected with pros for free" 매치 위저드가 있고, 프로젝트 유형 칩을 고르면 곧바로 리드 폼이다. 카드에는 **평점·리뷰수·"VERIFIED HIRES"·"BEST OF HOUZZ WINNER"·"Pay Online"** 배지가 붙고 "Sponsored"가 명시된다. 결과 목록이 비어 있는 지역(`nowhere-ks`, `56_no_area_pros.png`)에서도 **매치 위저드는 그대로 남아** 빈 화면을 리드 캡처로 전환한다.

### 2.7 프로 프로필 — AI가 쓴 소개문
`15`. 프로필 상단 요약은 **"This summary was automatically generated from this pro's business description, projects, reviews, and credentials."** 라고 자기 고지하는 AI 생성물이다. "Clients Like Most"(리뷰에서 뽑은 장점 3개), "Things to Know"까지 자동 생성되어 **읽는 사람의 판단 비용을 낮춘다**. 리뷰는 별점·날짜·Helpful 투표·정렬 4종.

### 2.8 문의 — 리드 품질을 만드는 인테이크
`17`·`17b`·`17c`. 유형→시기→예산을 **선택형 칩**으로 받고(전부 Optional), 마지막에 연락처. "Save this message to reuse with other pros" 체크박스는 **멀티 프로 문의를 장려**(Houzz는 같은 리드를 여러 프로에 판매). 전송 버튼 아래 문구가 계정 생성을 고지한다.

---

## 3. 로그인 게이트 위치 총괄

| 표면 | 게이트 | 근거 |
|------|--------|------|
| 홈, 사진 그리드, 필터, 검색 | 없음 | 실측 렌더 |
| 사진 상세 조회 | 없음 | 실측 렌더 |
| 사진 저장 | **있음(모달 → /signup)** | `08_save_login_gate.png` |
| Ideabook 개인 보관함 | 있음 | `/ideabooks`는 매거진만 공개 |
| 프로 디렉터리/프로필/리뷰 | 없음 | 실측 렌더 |
| 프로에게 메시지 전송 | **있음(전송 시 계정 생성)** | `17c` 문구 |
| Houzz Pro 기능 사용 | **있음(계정+reCAPTCHA, 플랜 파라미터 포함)** | `45_trial_signup_gate.png`, URL `/signup/ps=1/t=810/m=1014/s=HouzzProCMSLanding` |

게이트는 **"콘텐츠 소비 0, 저장/전송 2"** 로 정확히 가치 지점에만 놓여 있다. 다만 게이트의 문(門)은 전부 reCAPTCHA v2이고, 가입 후 첫 화면은 역할 2택 → 프로 분기라 **소비자를 공급자 퍼널로 회수하는 구조**다.

---

## 4. UI 사실 메모 (재현용)

- 사진 카드 링크 패턴: `/photos/<slug>-phvw-vp~<8자리 id>`, 카테고리: `/photos/<slug>-phbr<n>-bp~t_<id>`.
- 프로 링크 패턴: `/professionals/<category>/<slug>-pfvwus-pf~<id>`.
- 검색: `/query/<term>?opc=home` — 탭 Photos/Professionals/Stories/Discussions. **오타·무의미어("zzzqqqxyz")에도 "1,200 photos"가 나와 빈 상태가 사실상 없다**(`55_empty_search.png`).
- 라이트박스 클래스: `.hui-lightbox`, `.hui-lightbox__image-actions`(Save/Share), `.hui-lightbox__nav--prev/--next`, `.hui-lightbox__sidebar`(프로 카드), `.hui-lightbox__below`(관련).
- 문의 모달 클래스: `.hz-modal.hz-contact-pro-modal.hz-contact-pro-modal--guided-intake`.
- 푸터 고지: "© 2026 Houzz Inc." — 2026년판 IA가 반영된 상태.

---

## 부록 A — 접근성/차단 기록 (추정 금지 원칙)

| 표면 | 결과 | 증거 |
|------|------|------|
| `curl` + Safari/Chrome UA → `/photos`, `/professionals`, `/pro/pricing` | HTTP 200이지만 본문 3,038 bytes **Cloudflare "Client Challenge"** | `raw/www.houzz.com_photos.html`, `raw/try_photos.html` |
| `https://www.houzz.com/shop` | Cloudflare **403 Forbidden** (본문 24 bytes) — 브라우저에서도 동일 | curl/webkit 양쪽 재현 |
| `https://www.houzz.com/pro/pricing` | **404 Page Not Found** (실제 가격 페이지는 `/houzz-pro/pricing`) | webkit |
| Google Play (curl) | 403 잦음 → **WebKit 브라우저 렌더로 성공** | `40_gplay_houzz.png` |

## 부록 B — 미완료/미확인

1. **가입 완료 이후(로그인 상태) 화면**: `/signup`이 Google reCAPTCHA v2 체크박스를 요구하고, WebKit headless/headful 모두 `aria-checked=false`로 남아 제출이 반려됨("We're sorry, please re-enter the password and captcha text"). → `25_signup_state.png`, `26_signup_after_recaptcha.png`, `27_signup_headful.png`. 계정 기반 화면(개인 Ideabook, 저장 목록, 계정 설정)은 스크린샷 확보 실패 = **미확인으로 기록**.
2. **네이티브 앱 실행**: 시뮬레이터/실기기 없음 → 앱 내부 AR("View in My Room")은 스토어 메타·리뷰 텍스트로만 검증(FEATURES.md).
3. 로그인 상태에서만 보이는 "Save to Ideabook" 저장 후 UI, 프로에게 보낸 메시지 스레드 — 미확인.
