# Houzz 앱 스토어 조사 — 메타데이터·평점·리뷰 테마 (iOS/Android)

> 실측일 2026-12-13 (US 스토어프런트, en-US).
> 방법: **iTunes Search/Lookup API**(`https://itunes.apple.com/search?term=houzz&entity=software&country=us`, `/lookup?id=`) + **고객리뷰 RSS**(`https://itunes.apple.com/us/rss/customerreviews/page=N/id=<id>/sortby=mostrecent/json`, N=1..10) + App Store/Google Play 페이지 브라우저 렌더.
> 리뷰 RSS는 앱당 최대 10페이지 × 50건 = 500건 상한이며, 최신순만 제공된다(전체 평균 아님, **표본 편향 명시**).

---

## 1. 앱 메타데이터 (API 원값)

### 1.1 Houzz - Home Design & Remodel (소비자)
| 항목 | 값 |
|------|-----|
| App Store ID / bundle | `399563465` / `com.houzz.app` |
| 개발사 | Houzz Inc. |
| 가격 | Free (`price: 0.0`) |
| 부제(App Store 페이지) | "Remodeling Ideas & Local Pros" (`shots/42_appstore_houzz.png`) |
| 장르 | Lifestyle, Shopping |
| 등급 | 4+ |
| 버전 / 릴리스 | **26.10.2**, 2026-10-01 / 최초 2010-11-11 |
| 최소 OS / 크기 | iOS 17.0 / **250,694,656 bytes (250.7 MB)** |
| 언어 | DA, EN, FR, DE, IT, JA, RU, ES, SV (9) |
| iOS 평점 | **4.84307 / 325,449** |
| Awards·표기 | App Store "Editors' Choice" · Play "Editors' Choice" · Play **"Contains ads"** |
| Play 설치/평점 | **10M+ 다운로드 / 4.6 / 403K 리뷰** (`raw/gplay_houzz.txt`, `shots/40_gplay_houzz.png`) |
| Play 업데이트 | 2026-09-03 |

### 1.2 Houzz Pro
| 항목 | 값 |
|------|-----|
| App Store ID / bundle | `1488002482` / `com.houzz.pro` |
| 부제 | "Estimates, Invoices, 3D Plans" |
| 가격 | Free + **In-App Purchases** |
| 장르 | Business, Productivity |
| 버전 / 릴리스 | 26.11.20 (2026-11-28) / 2020-01-21 |
| 최소 OS / 크기 | iOS 17.0 / **406,447,104 bytes (406.4 MB)** |
| 언어 | 동일 9개 |
| iOS 평점 | **4.64652 / 5,095** |
| Play 설치/평점 | **100K+ / 2.9 / 1.45K 리뷰** (`shots/41_gplay_houzzpro.png`) |
| 최신 릴리스 노트 | "Multiple Project Addresses", "Punchlists in Task Center" |

### 1.3 스토어 간 평판 격차 (중요)

| 앱 | iOS | Google Play | 격차 |
|----|-----|-------------|------|
| 소비자 | 4.84 (325K) | 4.6 (403K) | -0.24 |
| **Pro** | **4.65 (5.1K)** | **2.9 (1.45K)** | **-1.75** |

Pro의 Play 2.9는 "현장(Android) 사용자"가 iOS 사무실 사용자보다 훨씬 가혹하다는 신호다. Pro 릴리스 노트가 "Punchlist/Task Center"처럼 **현장 기능**을 강화하는 방향인 것과 겹쳐 읽힌다(웹 데스크톱 대비 앱 기능 축소 불만: "Missing AI… I need desktop", 3★ 2026-06-27).

### 1.4 스토어 스크린샷 구성
- 소비자: iOS 5장 + iPad 5장, 파일명 규칙 `Houzz_ASO_1..5_iPhone_US_061625.jpg` → **ASO용으로 2025-06에 교체된 세트**(현재 페이지와 동일 5장 다운로드: `shots/app_Houzz-HomeDesign&Remodel_shot1..5.jpg`).
- Pro: iOS 7장 + iPad 6장(`shots/app_HouzzPro_shot1..7.jpg`), `HouzzPro_ASO_1..7`.
- 이미지 자체는 모델이 판독하지 못함(이 세션은 이미지 입력 미지원). **구성 사실만 기록**하고, 화면 내용 서술은 웹 실측(사진 그리드/프로필/Pro AI 페이지)으로 대체했다.

---

## 2. 리뷰 표본과 별점 분포

| 표본 | 건수 | 별점 분포 | 기간 |
|------|------|-----------|------|
| Houzz (소비자) | **500** | 5★ 247 (49.4%) · 4★ 20 (4.0%) · 3★ 31 (6.2%) · 2★ 47 (9.4%) · **1★ 155 (31.0%)** | 2021-10-10 ~ 2026-11-29 |
| Houzz Pro | **191** | 5★ 36 (18.8%) · 4★ 3 (1.6%) · 3★ 4 (2.1%) · 2★ 8 (4.2%) · **1★ 140 (73.3%)** | 2020-06-29 ~ 2026-08-04 |

**해석:** 소비자 앱은 **양극화**(5★ 49% vs 1★ 31%), Pro 앱은 **1★ 지배(73%)**. 누적 평균(4.84/4.65)과 최신 표본의 체감이 다르며, 이는 **최근 리뷰가 더 나쁘다**는 뜻이다(최신순 수집이므로).
※ Pro RSS가 191건에서 멈춘 것은 10페이지 소진이 아니라 **페이지 5부터 1,513 bytes 빈 응답**이었기 때문(수집 한계 기록).

---

## 3. 반복 테마 (건수 = 표본 내 정규식 매치 수, 복수 매치 허용)

### 3.1 소비자 앱 (n=500)
| 테마 | 건수 |
|------|------|
| **쇼핑/제품 기능 상실** (shop·buy·cart·no longer) | **74** |
| **가격/구독/페이월** | **55** |
| **로그인·계정 강요/마찰** | **46** |
| AI/3D/AR 기능 언급 | 44 |
| 크래시·멈춤·로딩 실패 | 31 |
| 느림·렉 | 13 |
| 광고·프로모션 피로 | 11 |
| 고객지원 무응답 | 11 |
| 검색·필터 불만 | 8 |
| 저장/Ideabook 고장 | 7 |

**대표 원문**
- 쇼핑 상실: "I used to shop here regularly." (1★, 2023-07-17) / "I love that you can **shop and buy the furniture** that compliments your space." (5★, 2023-04-13) — **2023년 리뷰의 쇼핑 칭찬이 2026년엔 이미 과거형**.
- 계정 마찰: "Good luck logging in — after the app they want you to log in with something. When you finally do, none of the pics from the searches show up. Just blank." (1★, 2023-07-17)
- 저장 고장: "Cool idea but it doesn't actually save my photos… when I try to go into the **View In My Room project**, it's blank." (2★, 2022-12)
- 3D 기대 불일치: "I wanted to make a 3D scene." — "But it's just photos. It's like a magazine app. It's beautiful. No doubt, but…" (3★, 2025-02-11)
- AR 부재: "I downloaded so I could preview flooring in an AR viewer, but could not find any flooring in the app that supported [it]" (2★, 2023-03)

### 3.2 Houzz Pro (n=191)
| 테마 | 건수 |
|------|------|
| **가격·구독·해지** | **81** |
| **리드 품질/리드 판매** | **64** |
| AI 기능 언급(찬반 혼재) | 60 |
| 쇼핑/제품(자재 주문) 이슈 | 33 |
| 로그인·계정 | 30 |
| 고객지원 무응답 | 22 |
| 크래시 | 19 |
| 광고·영업 전화 | 10 |
| 푸시 알림 | 2 |

**대표 원문**
- 해지·약정: "If you end up with the paid subscription, you will be stuck paying $149 for the full 12 months even if you cancel" (1★, 2026-06-07) · "they refuse to let us out of the 'contract'" (1★, 2026-04-06) · "12 month contracts that aren't properly disclosed" (1★, 2026-03-03)
- 리드: "**bogus leads**, difficult to cancel" (1★, 2026-03-03) · "Never got real leads… Sent me customers that needed services I didn't offer" (1★, 2025-05-14) · "They don't give you direct clients number or email… send it to multiple other source" (1★, 2025-03-07)
- 영업 압박: "We were hit with multiple calls after signing up pushing 'add ons'" (1★, 2026-03-17)
- AI 불신: "the scanning is not accurate within a couple inches up to several feet. Drawings are not detailed" (1★, 2026-05-18) · "Ai is free if you don't buy houzz" (1★, 2026-05-18)
- AI 긍정: "stepped up there ai assist tools over the last couple years and the crm is just incredibly user friendly" (5★, 2026-08-04)

### 3.3 칭찬 테마 (4★ 이상만)
| 테마 | 소비자 | Pro |
|------|--------|-----|
| 영감/사진/아이디어 | **149** | 1 |
| 사용 편의 | 24 | 8 |
| 프로·리뷰 유용 | 17 | 2 |
| Ideabook/저장 | 9 | 2 |

칭찬의 중심은 **"영감·사진"**(소비자 500건 중 149건, 30%)이다. Houzz 앱의 존재 이유가 **탐색 그 자체**임을 리뷰가 재확인한다. 반면 Pro의 긍정은 CRM/프로젝트 관리 등 **업무 도구**에 흩어져 있고, 가격·리드가 부정을 지배한다.

---

## 4. 온보딩·탭 구조 (관찰 가능한 범위)

- **웹→앱 유도**: 모바일웹 상단 고정 배너 `★★★★★ 300K Reviews · "The #1 app for home design & remodeling" · [Open in App] / [Not now]` (`shots/02_home_mobile.png`, `50_mobile_grid.png`). 즉 앱은 **웹 탐색 도중 상시 업셀**된다.
- **앱 설명의 기능 순서 = 온보딩 우선순위 추정**: 사진 20M장 → 저장/공유 → 프로 3M명 연결·리뷰 → 아티클/뉴스레터·Houzz TV → Advice 토론. (전문 인용: "Get the Best Home Design Ideas / Find, Hire and Collaborate with the Best Home Professional / Read Articles… / Get Advice")
- **Pro 앱 설명 순서**: PLANNING(3D Floor Plans, Photorealistic Renders, Automated Takeoffs, Clipper) → FINANCIAL SUITE → 프로젝트 관리 → AI → 모바일. **AI/3D가 맨 앞** = Pro 앱은 시각화를 훅으로 쓴다.
- 권위 차용: "The New York Times list of 'best apps for home improvement'", "Washington Post 'single best source'", "CNN 'Wikipedia of interior and exterior design'" — 설명문에 3개 언론사 인용.
- 평가 부재로 **탭 개수·순서는 직접 확인 불가**(앱 미실행). 웹 IA로 유추하면 Ideas(사진)·Find Pros·Ideabook·계정이며, 이는 스토어 스크린샷 세트와 일치하는 방향이나 **확정 아님**.

---

## 5. 스토어 페이지의 전환 장치

- iOS: "Editors' Choice" 배지, 4.8 표기(소수 1자리 반올림), 325K RATINGS, 무료, 4+, 250.7MB.
- Play: "Editors' Choice", 4.6/403K, **"Contains ads"** 명시, 10M+ 다운로드, Data safety 섹션(위치·개인정보 공유 고지).
- Play 소비자 앱 리뷰 403K는 iOS(325K)보다 많다 — **Android가 저가·대량 세그먼트**이며 그쪽 평점이 더 낮다(4.6 vs 4.84).
- Pro 앱은 "In-App Purchases" 표기 = 스토어 안에서도 추가 과금 존재.

---

## 6. 우리 제품 관점

1. **앱 스토어 카피는 "영감 3문장 → 프로 연결"로 시작**한다. 사진→시안→견적 앱도 첫 화면 문구를 "영감"으로 열고 기능은 뒤에 두는 편이 다운로드 전환에 유리(단, 리뷰가 지적하듯 영감만 있고 실행이 없으면 3★).
2. **"View in My Room"이 스토어 설명에서 사라진 상태** — 우리 앱은 반대로 **부제에 AR/인룸을 넣는 것**이 즉시 차별화.
3. Pro 평판의 핵심 파괴자는 **가격·약정·리드**. 스토어 설명에 "12개월 약정/해지 방법/리드 공유 범위"를 명문화하면 1★의 상당 부분을 선제 방어할 수 있다.
4. 리뷰 응답 운영: Pro 1★ 73%인데 설명문에 해지·환불 FAQ가 없다 → **스토어 설명 내 미니 FAQ**가 필요.
