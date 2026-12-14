# 출처·시도 로그 (전수)

> 모든 주장의 URL과 시도 결과. `200`은 브라우저(WebKit) 렌더 성공, `404`/`403`/`503`은 실패 기록. `curl` 열은 Cloudflare 차단 여부 증거.
> 재현 스크립트: `scripts/pw*.mjs` (OUT 경로는 절대경로 고정).

## A. 성공 (200, 실측 근거로 사용)

| URL | 용도 | 산출물 |
|-----|------|--------|
| `https://www.houzz.com/` | 소비자 홈·GNB·앱 배너 | `01_home_desktop.png`, `02_home_mobile.png` |
| `https://www.houzz.com/photos/kitchen-ideas-and-designs-phbr0-bp~t_709` | 사진 그리드·17 패싯 필터·총량 카운터 | `03`, `04`, `05`, `50`, `51` |
| `https://www.houzz.com/photos/armonk-residence-transitional-kitchen-new-york-phvw-vp~11897360` | 라이트박스 상세·Save 게이트·프로 카드 | `06`, `07`, `08`, `18`, `52` |
| `https://www.houzz.com/signup` | 저장 유도 가입(의도 파라미터)·역할 2택·reCAPTCHA | `22`~`27` |
| `https://www.houzz.com/ideabooks` | Ideabook→매거진 전환 | `11`, `29` |
| `https://www.houzz.com/ideabooks/research` | 리서치 리포트 허브 | `10` |
| `https://www.houzz.com/professionals/interior-designer/probr0-bo~t_11785` | 프로 디렉터리·매치 위저드·배지·Sponsored | `12`, `12b`, `12c`, `13`, `56` |
| `https://www.houzz.com/professionals/interior-designers-and-decorators/soko-design-pfvwus-pf~1168091197` | 프로 프로필 구조·AI 요약·문의 인테이크 | `15`, `16*`, `17*` |
| `https://www.houzz.com/houzz-pro/pricing` | Pro 가격($249 데이터·좌석 $50·415회 상한·ROI 계산기) | `30`, `31`, `32` |
| `https://www.houzz.com/houzz-pro/interior-design-software-pricing` | 디자이너 플랜 $0→$99/mo, 좌석 $60 | `33` |
| `https://www.houzz.com/houzz-pro/demo-request?sourceCommandName=HouzzProCMSLanding…` | 데모 리드 폼 필드 | `46` |
| `https://www.houzz.com/signup/ps=1/t=810/m=1014/u=…/s=SG91enpQcm9DTVNMYW5kaW5n` | 무료체험 게이트(플랜 파라미터) | `45` |
| `https://pro.houzz.com/pro` | Pro 허브 | — |
| `https://pro.houzz.com/for-pros/software-ai-ar-tools` | AI 허브(어시스턴트·노트·3D·모바일) | `34`, `raw/pro_ai_ar_tools.txt` |
| `https://pro.houzz.com/for-pros/feature-3d-floor-plan` | 2D→3D·LiDAR 스캔·AR 투어·렌더 | `35` |
| `https://pro.houzz.com/for-pros/takeoff` | AI 도면 판독(면적/길이/수량) | `36` |
| `https://pro.houzz.com/for-pros/feature-estimates` | AI 견적(프롬프트/음성·2.5x) | `37` |
| `https://pro.houzz.com/for-pros/feature-mood-board` | 무드보드(공급측 보드) | `38` |
| `https://pro.houzz.com/for-pros/feature-selections` | 셀렉션 보드 | `39` |
| `https://www.houzz.com/products` | Shop Houzz 종료 고지 | `raw` 텍스트 |
| `https://www.houzz.com/query/zzzqqqxyz?opc=home` | 퍼지 검색(빈 상태 없음) | `55` |
| `https://www.houzz.com/query/Houzz%20Protect?opc=home` | Protect 부재 교차 확인 | `57` |
| `https://help.houzz.com/s/global-search/view%20in%20my%20room` | 인룸 문서 부재 | `raw` |
| `https://help.houzz.com/s/global-search/room%20boards` | 보드 문서 부재 | `raw` |
| `https://help.houzz.com/s/global-search/houzz%20protect` | Protect 프로그램 부재 | `raw/help_protect_search.txt` |
| `https://itunes.apple.com/search?term=houzz&entity=software&country=us` | 앱 후보 탐색(21건) | `raw/itunes_search.json` |
| `https://itunes.apple.com/lookup?id=399563465&country=us` | Houzz 메타 | `raw/itunes_lookup_399563465.json` |
| `https://itunes.apple.com/lookup?id=1488002482&country=us` | Houzz Pro 메타 | `raw/itunes_lookup_1488002482.json` |
| `https://itunes.apple.com/us/rss/customerreviews/page=1..10/id=399563465/sortby=mostrecent/json` | 리뷰 500건 | `raw/reviews/399563465_p*.json` |
| `https://itunes.apple.com/us/rss/customerreviews/page=1..10/id=1488002482/sortby=mostrecent/json` | 리뷰 191건(5페이지부터 빈 응답) | `raw/reviews/1488002482_p*.json` |
| `https://apps.apple.com/us/app/houzz-home-design-remodel/id399563465` | 스토어 페이지(부제·4.8·Editors' Choice) | `42` |
| `https://apps.apple.com/us/app/houzz-pro/id1488002482` | 스토어 페이지(IAP·부제) | `43` |
| `https://play.google.com/store/apps/details?id=com.houzz.app&hl=en_US` | Play(4.6·403K·10M+·Contains ads) | `40` |
| `https://play.google.com/store/apps/details?id=com.houzz.pro&hl=en_US` | Play(2.9·1.45K·100K+) | `41` |
| `https://is1-ssl.mzstatic.com/…/Houzz_ASO_*.jpg` | 스토어 스크린샷 12장 | `app_*_shot*.jpg` |

## B. 실패·부재 (기록)

| URL | 결과 | 의미 |
|-----|------|------|
| `https://www.houzz.com/photos`, `/professionals`, `/pro/pricing` (curl) | 200 + 3,038 bytes Cloudflare "Client Challenge" | curl 단독 검증 불가 → 브라우저 필수 |
| `https://www.houzz.com/pro/pricing` | **404** | 실제 가격은 `/houzz-pro/pricing` |
| `https://www.houzz.com/shop` | **403 Forbidden** (curl 24 bytes, WebKit에서도 403) | 쇼핑 표면 폐쇄 |
| `https://www.houzz.com/view-in-my-room` | **404** | 인룸 기능 진입점 없음 |
| `https://www.houzz.com/myroom` | **404** | 〃 |
| `https://www.houzz.com/visual-match` | **404** | Visual Match 진입점 없음 |
| `https://www.houzz.com/room-boards`, `/roomboards` | **404** | Room Board 부재 |
| `https://www.houzz.com/3d` | 200, 사진 검색 결과 | 3D 도구 아님 |
| `https://www.houzz.com/houzz-protect`, `/protect`, `/houzz-pro/houzz-protect` | **404** (각각 HTML 404 / `Cannot GET`) | 보증 프로그램 문서 부재 |
| `https://pro.houzz.com/protect` | **503** | 〃 |
| `https://www.houzz.com/houzz-pro/advertising` | 404 `Cannot GET` | 광고 가격 별도 페이지 없음("Get Pricing" CTA만) |
| `https://pro.houzz.com/pricing` | **503** | 가격은 houzz.com 하위 경로가 정본 |
| `https://apps.apple.com/...` (모바일 UA) | goto 타임아웃 | 데스크톱 UA로 재시도 성공 |
| `/signup` 제출 | reCAPTCHA v2 `aria-checked=false` → "please re-enter the password and captcha text" | 로그인 후 화면 미확인 |

## C. 수집 한계

1. 리뷰 RSS는 앱당 10페이지(500건) 상한, 최신순 → **표본 편향**(최근 리뷰가 더 부정적).
2. Pro 리뷰는 5페이지부터 1,513 bytes 빈 응답 → 191건에서 정지.
3. 앱 네이티브 실행 없음 → 인룸/AR 내부 화면 미검증.
4. 계정 미생성 → 저장 후 Ideabook, 메시지 스레드 미검증.
5. 이미지 판독 불가(모델 이미지 입력 미지원) → 스크린샷 구성은 파일·DOM 텍스트 기준.
6. Houzz Protect: 공개 문서 부재만 확정, 내부 운영 여부는 미확정.
