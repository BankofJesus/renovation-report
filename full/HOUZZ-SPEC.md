# Houzz 기반 디자인 스펙 (통합)

> Houzz 해부에서 도출. 개별 파일은 `deliverables/houzz-report/spec/`.

## 목차

1. [DESIGN-PRINCIPLES.md](#design-principles)
2. [TOKENS.md](#tokens)
3. [tokens.css](#tokens-css)
4. [COMPONENTS.md](#components)
5. [LAYOUTS.md](#layouts)
6. [STATES-MOTION.md](#states-motion)
7. [A11Y.md](#a11y)
8. [COPY-TONE.md](#copy-tone)
9. [DO-NOT.md](#do-not)

---


## DESIGN-PRINCIPLES.md

# 디자인 원칙 — 사진에서 견적으로

> Houzz 해부(`research/houzz/`)에서 뽑은 원리는 **사진이 주인공인 화면**에 최적화되어 있다. 우리 제품은 사진으로 시작하지만 **금액이 주인공인 화면**으로 끝난다. 따라서 원리를 그대로 옮기지 않고 재해석한다.
> 적용 범위: 앱 전체. 각 원칙은 판정 기준이다(충돌 시 위 번호 우선).

1. **사진은 증거, 숫자는 결론.** 사진은 공간을 보여주는 증거일 뿐, 화면의 목적은 결정이다. 사진 아래에는 항상 금액·신뢰도·근거가 따라붙는다.
   - 적용: 시안 카드 하단 `P50 +$2,400` / 금지: 사진만 있는 갤러리 뷰
2. **한 화면에 한 결정.** 촬영·분석·시안·자재·견적·입찰은 각각 별도 화면. Houzz식 무한 그리드로 섞지 않는다.
   - 적용: 16화면 단계 구조 / 금지: 홈에 견적·사진·프로 혼합
3. **크롬은 1px과 여백으로.** 라운드 4~12px, 그림자 2단, 테두리 1px. 장식이 데이터를 이기지 않는다.
   - 적용: 카드 기본 `1px solid var(--line)` / 금지: 그라디언트 테두리·과한 블러
4. **웜 뉴트럴 위의 단일 액센트.** 배경은 웜 오프화이트, 액센트는 테라코타 1색, "검증됨"만 그린. 3색 이상 브랜드 혼용 금지(Houzz의 그린·베이지·블랙 공존 반면교사).
5. **신뢰도는 색+형태+텍스트 3중.** 색만으로 구분하지 않는다(색각 이상). `●●○ 62%` + "실측 권장" 문구 병기.
6. **저신뢰를 숨기지 않는다.** 저신뢰 항목은 접지 않고 P80을 올리고 실측 CTA를 붙인다.
7. **모바일 1열이 기본.** 390px에서 촬영→견적이 완주된다. 데스크톱은 비교용 2펜일 뿐, 고정폭 금지.
8. **모든 숫자에 출처·시점.** 라인 탭 → 근거 시트. 출처 없는 숫자는 렌더 불가.

## 판정 예

| 상황 | 통과 | 반려 |
|---|---|---|
| 시안 카드 | 이미지 + 금액 델타 + 구조 유지 배지 | 이미지 + 하트만 |
| 견적 합계 | `P50 $47,550 / P80 $56,900` + 산식 링크 | `$47,550~` 단일 범위 |
| 로딩 | 5단계 진행 표시 + 스켈레톤 | 스피너만 |
| 빈 상태 | "사진 3장이 필요해요" + 촬영 CTA | "결과 없음" |



## TOKENS.md

# TOKENS — 명명·산출 근거

> 실제 값은 `tokens.css`(붙여넣기용). 여기서는 **왜 이 값인지**와 Houzz 대응만 기록한다.
> Houzz 대응 표기: `HZ:` = 원본 토큰/관찰. 우리 값은 재계산·재명명했다.

## 1. 색

| 우리 토큰 | 값 | 대비 | HZ 대응 | 판단 |
|---|---|---|---|---|
| `--brand-700` | `#8C421D` | 7.21 on white | green `#006353`(7.22) | 액센트 텍스트·아이콘 |
| `--brand-600` | `#9A4A22` | 6.22 on white / 5.87 on paper | — | **주 브랜드** |
| `--brand-500` | `#B4552D` | 4.91 on white, 4.26 on soft | green `#007562`(5.64) | 필 버튼(흰 글자 6.22) |
| `--brand-soft` | `#F8EDE4` | — | green tint | 배지·선택 배경 |
| `--ok-600` | `#2F6B4F` | 6.29 on white / 5.55 on soft | green tint 계열 | "검증됨" 전용 |
| `--warn-600` | `#8A5A12` | 5.9 on white | yellow shade | 주의 |
| `--bad-600` | `#A33B32` | 6.0 on white | red shade | 위험·누락 |
| `--ink-900` | `#1C1917` | 17.49 | beige-1100 `#2b2b28`(13.16) | 본문 |
| `--ink-700` | `#3B3631` | 11.6 | beige-1000 | 강조 본문 |
| `--ink-500` | `#514A44` | 8.7 | beige-900 | 보조 본문 |
| `--ink-400` | `#6E665E` | 5.64 / 5.32 on paper | beige-800 `#727169`(4.73) | 메타·캡션 |
| `--ink-300` | `#8A8078` | 3.86 → **소형 금지** | beige-700(3.86 동일) | 아이콘 보조만 |
| `--paper` | `#FBF8F4` | — | beige-200 | 화면 배경 |
| `--surface` | `#FFFFFF` | — | white | 카드 |
| `--line` | `#E4DCD3` | — | beige-400 | 구분선 1px |
| `--line-strong` | `#CFC4B8` | — | beige-500 | 입력 테두리 |

**규칙:** Houzz는 보조 텍스트를 3.86:1·2.68:1로 써서 소형에서 미달했다. 우리는 `--ink-300`을 **14px 이상에서만** 허용하고 본문·캡션은 `--ink-400` 이상.

## 2. 타입

- `--font-sans`: `"Figtree", "Apple SD Gothic Neo", system-ui, sans-serif` — Houzz와 동일 계열(공개 폰트).
- `--font-display`: `"Blacker Pro", "Times New Roman", serif` — 마케팅·표지 한정. HZ의 BlackerPro와 같은 역할.
- 스케일(clamp, 390→1280): display 44→64 / h1 30→40 / h2 22→28 / h3 17→19 / body 16→17 / small 14 / micro 12.
- 행간: display 1.05 / heading 1.25 / body 1.65 / small 1.5. 자간: display −0.03em, heading −0.02em, body −0.005em.
- 숫자는 `font-variant-numeric: tabular-nums`.

## 3. 간격·형태·모션

- 간격: 8pt `--sp-1..12` (4,8,12,16,24,32,40,48,64,80,96,128). 4pt half-step은 아이콘 내부에만.
- 반경: `--r-sm 6` / `--r-md 12` / `--r-lg 20` / `--r-full 9999` (HZ 2/4/8/16보다 한 단계 큼 — 사진 카드가 부드러워야 함).
- 그림자: `--sh-1`(카드) / `--sh-2`(시트·모달) 2단만. HZ는 거의 없음 → 데이터 화면에서 층위가 사라지므로 2단만 도입.
- 모션: `--dur-fast 120ms` / `normal 200` / `slow 320`, `--ease-out cubic-bezier(.2,.8,.2,1)`, `--ease-in cubic-bezier(.4,0,1,1)`.
- z-index: `--z-sheet 40 / --z-modal 50 / --z-toast 60`.

## 4. 브레이크포인트

| 이름 | 값 | 용도 |
|---|---|---|
| mobile | < 640 | 1열, 하단 고정 CTA |
| tablet | 640–1024 | 2열, CTA 하단 |
| desktop | ≥ 1024 | 최대 1200 컨테이너, 2펜(이미지/견적) |
| wide | ≥ 1440 | 컨테이너 1200 고정, 여백만 증가 |

Houzz의 뷰포트 `width=1024` 고정은 채택하지 않는다.



## tokens.css

```css
/* ============================================================
   Renovation app — design tokens v1
   파생: Houzz teardown (2026-12-13). 값 재계산·재명명.
   규칙: 원시 값 직접 사용 금지. 시맨틱 토큰만 사용.
   대비: 주석의 비율은 WCAG 계산값(4.5 미만은 용도 제한).
   ============================================================ */

:root {
  /* brand (terracotta) */
  --brand-700: #8C421D;      /* 7.21:1 on #fff — 텍스트/아이콘 */
  --brand-600: #9A4A22;      /* 6.22:1 — 주 브랜드 텍스트 */
  --brand-500: #B4552D;      /* 4.91:1 — 필 버튼(흰 글자 6.22) */
  --brand-400: #C97A4E;
  --brand-soft: #F8EDE4;
  --brand-tint: #FCF5EF;

  /* status */
  --ok-700: #24543E;
  --ok-600: #2F6B4F;         /* 6.29:1 */
  --ok-soft: #E9F3ED;
  --warn-700: #6E4810;
  --warn-600: #8A5A12;       /* 5.90:1 */
  --warn-soft: #FBF1DD;
  --bad-700: #7F2E27;
  --bad-600: #A33B32;        /* 6.00:1 */
  --bad-soft: #FAECEA;

  /* ink */
  --ink-900: #1C1917;        /* 17.49:1 */
  --ink-700: #3B3631;        /* 11.60:1 */
  --ink-500: #514A44;        /* 8.70:1 */
  --ink-400: #6E665E;        /* 5.64:1 — 캡션/메타 */
  --ink-300: #8A8078;        /* 3.86:1 — 14px 이상만 */
  --ink-inverse: #FFFFFF;

  /* surfaces */
  --paper: #FBF8F4;
  --surface: #FFFFFF;
  --surface-2: #F4EFE9;
  --surface-3: #EDE6DE;
  --overlay: rgba(28, 25, 23, .42);

  /* lines */
  --line: #E4DCD3;
  --line-strong: #CFC4B8;
  --line-focus: #9A4A22;

  /* type */
  --font-sans: "Figtree", "Apple SD Gothic Neo", "Pretendard", system-ui, sans-serif;
  --font-display: "Blacker Pro", "Times New Roman", Georgia, serif;
  --fs-display: clamp(2.75rem, 1.6rem + 3.2vw, 4rem);
  --fs-h1: clamp(1.875rem, 1.35rem + 1.6vw, 2.5rem);
  --fs-h2: clamp(1.375rem, 1.15rem + .8vw, 1.75rem);
  --fs-h3: clamp(1.0625rem, 1rem + .25vw, 1.1875rem);
  --fs-body: clamp(1rem, .97rem + .12vw, 1.0625rem);
  --fs-small: .875rem;
  --fs-micro: .75rem;
  --lh-display: 1.05;
  --lh-heading: 1.25;
  --lh-body: 1.65;
  --lh-tight: 1.4;
  --ls-display: -.03em;
  --ls-heading: -.02em;
  --ls-body: -.005em;
  --ls-caps: .08em;
  --fw-regular: 400;
  --fw-medium: 550;
  --fw-bold: 700;
  --fw-black: 800;

  /* spacing (8pt) */
  --sp-1: 4px;  --sp-2: 8px;  --sp-3: 12px; --sp-4: 16px;
  --sp-5: 24px; --sp-6: 32px; --sp-7: 40px; --sp-8: 48px;
  --sp-9: 64px; --sp-10: 80px; --sp-11: 96px; --sp-12: 128px;
  --gutter: clamp(16px, 4vw, 32px);
  --container: 1200px;

  /* radius */
  --r-sm: 6px; --r-md: 12px; --r-lg: 20px; --r-full: 9999px;

  /* shadow (2 levels only) */
  --sh-1: 0 1px 2px rgba(28,25,23,.05), 0 8px 20px -14px rgba(28,25,23,.18);
  --sh-2: 0 4px 12px rgba(28,25,23,.10), 0 24px 48px -24px rgba(28,25,23,.28);

  /* motion */
  --dur-fast: 120ms; --dur-normal: 200ms; --dur-slow: 320ms;
  --ease-out: cubic-bezier(.2,.8,.2,1);
  --ease-in: cubic-bezier(.4,0,1,1);

  /* z */
  --z-sticky: 20; --z-sheet: 40; --z-modal: 50; --z-toast: 60;
}

/* dark: 시스템 설정 따름. 사진 대비를 위해 표면만 어둡게, 브랜드 유지 */
@media (prefers-color-scheme: dark) {
  :root {
    --paper: #14110F; --surface: #1C1917; --surface-2: #24201C; --surface-3: #2C2722;
    --ink-900: #F7F3EE; --ink-700: #E4DDD4; --ink-500: #C3B9AE; --ink-400: #A79C90; --ink-300: #8C8177;
    --line: #332D28; --line-strong: #463E37;
    --brand-600: #E29A6E; --brand-700: #EFB08A; --brand-soft: #2E211A; --brand-tint: #241A15;
    --ok-600: #7BC49C; --ok-soft: #16261D; --warn-600: #E0B25F; --warn-soft: #2A2113;
    --bad-600: #EF9187; --bad-soft: #2C1917;
    --ink-inverse: #14110F;
    --sh-1: 0 1px 2px rgba(0,0,0,.4), 0 8px 20px -14px rgba(0,0,0,.6);
    --sh-2: 0 4px 12px rgba(0,0,0,.5), 0 24px 48px -24px rgba(0,0,0,.8);
  }
}

@media (prefers-reduced-motion: reduce) {
  :root { --dur-fast: 0ms; --dur-normal: 0ms; --dur-slow: 0ms; }
}

/* 유틸 */
.u-container { width: min(100% - calc(var(--gutter) * 2), var(--container)); margin-inline: auto; }
.u-tabular { font-variant-numeric: tabular-nums; }
.u-caps { font-size: var(--fs-micro); letter-spacing: var(--ls-caps); text-transform: uppercase; font-weight: var(--fw-black); color: var(--ink-400); }
.u-sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
:focus-visible { outline: 2px solid var(--line-focus); outline-offset: 2px; border-radius: var(--r-sm); }

```


## COMPONENTS.md

# COMPONENTS — 컴포넌트 명세

> 8개 컴포넌트. 각 항목: 목적 · 구조 · 상태 · 접근성 · Houzz 대응.
> Houzz 대응은 **차용/변형/회피**를 명시한다. 구현은 시맨틱 토큰만 사용.

---

## C1. PhotoCard (시안 카드)

- 목적: 시안 A/B/C와 시공 전/후를 동일 비율로 비교.
- 구조: `figure > img + Badge(구조 유지) + PriceDelta + SaveButton` / 캡션에 시안명·핵심 자재.
- 비율: 4:3 고정, `object-fit: cover`. 390px 1열, 768px 2열, 1024px 3열.
- 상태: default / hover(이미지 1.02, 델타 강조) / focus(카드 링) / loading(스켈레톤 블록) / error(회색 + 재생성).
- a11y: `alt`에 시안 요약("세이지 셰이커 캐비닛, 웜 오크 바닥"), 저장 버튼 `aria-pressed`, 카드 전체가 링크면 내부 버튼은 `stopPropagation` + 키보드 도달 보장.
- HZ 대응: `hz-card` + 사진 그리드 — **차용(비율·호버 최소화)**, 변형: 델타 배지 추가.

## C2. CaptureGuide (촬영 가이드)

- 목적: 6컷을 정확히 유도. 측정 중임을 신뢰로 전환.
- 구조: 카메라 뷰 + 3분할 그리드 + 실시간 측정 칩(`폭 3.24m ±4cm`) + 카운터 `2/6` + 재촬영 사유.
- 상태: idle / framing(가이드 벗어남 경고) / captured(검수) / low-quality(재촬영) / permission-denied.
- a11y: 셔터 44px, 햅틱, 화면 낭독 "2번째 컷, 창틀을 프레임 안에".
- HZ 대응: 없음(신규). 사진 업로드 UX만 참조.

## C3. MaterialRow (자재 행)

- 목적: SKU·단가·증감액을 한 줄에서 비교.
- 구조: `radio + name + grade + unit_rate + delta + info button`.
- 상태: default / selected / disabled(품절) / loading(단가) / error(단가 조회 실패 시 "확인 필요").
- a11y: 라디오 그룹 `fieldset/legend`, 증감은 `+$1,840`을 텍스트로, `info`는 `aria-expanded`.
- HZ 대응: 제품 카드 — **회피(가격 숨김)**, 변형: 단가·델타 노출.

## C4. QuoteLine (견적 라인)

- 목적: 항목·수량·단가·신뢰도를 한 행에.
- 구조: `name + qty/unit + rate + confidence(●●○ 62%) + info`.
- 상태: default / expanded(산식·출처) / low-confidence(앰버 보더) / edited(사용자 보정) / excluded.
- a11y: `<dl>` 또는 표, 각 행에 "근거 보기" 라벨, 합계는 `aria-live="polite"`.
- HZ 대응: 리스트 카드 — **차용(행 밀도)**, 변형: 신뢰도 열 추가.

## C5. TotalBar (합계 바)

- 목적: P50/P80과 남은 예산을 스티키로.
- 구조: `P50(대) / P80(소) / 예산 게이지 / CTA`.
- 상태: normal / over-budget(bad) / provisional(점선) / locked(입찰 후).
- a11y: 모바일 하단 고정, `role="status"` 갱신 알림, "예상 상한" 문구 포함.
- HZ 대응: 없음 — **신규**.

## C6. EvidenceSheet (근거 시트)

- 목적: 단가 출처·산식·신선도·대체재.
- 구조: 드래그 시트, `source(SKU·유통·날짜) + basis + alternatives`.
- 상태: closed / peek / full / loading.
- a11y: `role="dialog" aria-modal`, 포커스 트랩, ESC, 드래그 핸들에 44px 타깃.
- HZ 대응: `hz-autosuggest` 패널 참조 — **변형**.

## C7. BidCompare (입찰 비교)

- 목적: 동일 항목 기준 3사 비교, 누락·과다 플래그.
- 구조: 표(항목 × 시공사), 플래그 셀, 하단 신뢰 지표(변경주문 이력·보증).
- 상태: empty / partial(1~2사) / complete / stale(48h 경과).
- a11y: `<table>` + `caption`, 플래그는 아이콘+텍스트, 가로 스크롤 시 첫 열 고정.
- HZ 대응: 프로 비교 리스트 — **회피(정규화 없음)**, 변형: 항목 코드 정렬.

## C8. ClauseCard (조항 카드)

- 목적: 뜻·왜·물어볼 질문. 위험 등급 배지.
- 구조: 제목 + severity + 3섹션 + 질문 복사.
- 상태: default / critical / resolved / waived(사유).
- a11y: `article` + 제목 계층, severity는 텍스트+색, 질문 복사 성공 알림.
- HZ 대응: 없음 — **신규**.



## LAYOUTS.md

# LAYOUTS — 브레이크포인트별 화면 구조

결론: Houzz의 `<meta viewport width=1024>` 고정은 채택하지 않는다. 모바일 1열에서 촬영→견적이 완주되고, 데스크톱은 비교를 돕는 2펜으로 확장한다.

## Mobile 390 (기본)

- 컨테이너: 좌우 16px, 세이프에어리어 준수.
- 상단: 진행률(`3/5`) + 닫기. GNB 없음.
- 하단: 고정 CTA + 합계 요약(견적 화면은 `P50/P80`).
- 카드: 1열. 사진 4:3. 자재·견적 행은 풀폭, 탭 타깃 최소 48px.
- 시트: 화면 하단에서 올라오는 전체폭. 최대 76vh.

## Tablet 768

- 컨테이너: 24px, 최대 720.
- 사진 그리드 2열, 견적 그룹은 2열 접기 카드.
- 상세/근거는 오른쪽 336px 사이드 시트(모바일 시트와 동일 컴포넌트, 위치만 변경).

## Desktop 1024+

- 컨테이너: 최대 1200, 중앙 정렬, 좌우 최소 32.
- 견적 화면 2펜: 좌 58% 이미지/시안, 우 42% 스티키 견적(합계 상단 고정).
- 표(입찰 비교)는 12열 그리드. 첫 열 고정, 가로 스크롤은 표 내부만.
- 상단 내비: 얇은 56px 바(로고·프로젝트명·저장 상태·계정). Houzz식 거대 GNB 금지.

## Wide 1440+

- 컨테이너 1200 고정. 여백만 증가. 텍스트 행간 폭은 본문 68ch 이내.

## 화면별 골격

| 화면 | 모바일 | 데스크톱 |
|---|---|---|
| 시작 | 풀블리드 사진 + 하단 CTA | 좌 사진/우 카피·CTA |
| 촬영 | 카메라 풀스크린 | 중앙 420 카메라 + 우 팁 |
| 견적 | 1열 라인 + 하단 합계 | 2펜, 우측 합계 스티키 |
| 입찰 비교 | 카드 전환(시공사 탭) | 표 |
| 계약 리뷰 | PDF 뷰어 위 시트 | 좌 PDF/우 finding 목록 |

## 금지

- 가로 스크롤이 페이지 전체에 생기는 고정폭.
- 데스크톱에서 사진이 화면의 70%를 넘겨 금액이 스크롤 밖으로 밀리는 배치.



## STATES-MOTION.md

# STATES & MOTION

## 로딩

| 단계 | 표현 |
|---|---|
| 0–1초 | 스켈레톤(카드 형태 유지, shimmer 없음 — 움직임 최소) |
| 1초+ | 진행 문구 + 단계 표시 `분석 중 2/5 · 치수 추정` |
| 10초+ | "실측이 더 빠를 수 있어요" 보조 CTA |
| 실패 | 원인 1문장 + 재시도 + 대안(수동 입력) |

원칙: 진행률은 **가짜 퍼센트 금지**, 단계 이름으로.

## 신뢰도 상태

| 등급 | 시각 | 문구 |
|---|---|---|
| 높음 ≥.8 | ●●● + `--ok-600` | "근거 충분" |
| 보통 .5–.8 | ●●○ + `--warn-600` | "추정" |
| 낮음 <.5 | ●○○ + `--bad-600` + 앰버 보더 | "실측 권장" |

색만으로 구분 금지. 도트는 `aria-label` 포함.

## 모션 토큰 적용

| 요소 | 토큰 |
|---|---|
| 시트 열기/닫기 | `--dur-slow` `--ease-out` / 닫기 `--dur-normal` `--ease-in` |
| 카드 hover 이미지 | `--dur-fast` scale 1.02 |
| 합계 갱신 | `--dur-normal` 숫자 교체 + `aria-live` |
| 배지 등장 | `--dur-fast` opacity/translateY(4px) |
| 페이지 전환 | `--dur-normal` fade |

`prefers-reduced-motion` 시 전부 0ms, 단 `aria-live` 알림은 유지.

## 빈/에러 상태

- 사진 0장: "주방 사진 3장이 필요해요" + 촬영 CTA + 예시 3장.
- 단가 없음: 라인에 "단가 확인 필요", P80 +15% 가중.
- 시공사 없음: "이 지역은 준비 중" + 대기 등록 + 예상 커버리지 일자.
- 계약서 파싱 실패: 페이지별 재촬영 + 텍스트 붙여넣기 대안.

## 잠금 상태

- critical finding 존재: 서명 버튼 disabled + 사유 툴팁 + "수정 요청서 보내기".
- 입찰 마감 후 라인 수정: 읽기 전용 배너 + "변경주문으로".



## A11Y.md

# A11Y — 접근성 요구

기준: WCAG 2.2 AA. 아래는 전부 수용 테스트 항목이다.

## 대비

- 본문 4.5:1, 대형(24px/18.66px bold) 3:1, 비텍스트 UI 3:1.
- `--ink-300`(3.86:1)은 **14px 이상 + 짧은 라벨**에만. 캡션·수치 단위는 `--ink-400`.
- 브랜드 필 버튼: `--brand-500` 배경 + 흰 글자(6.22:1) / 보더 `--brand-700`.
- 소프트 배경 위 텍스트는 `--brand-700` 이상(5.87:1).
- 검증 표: 조합별 계산값을 `TOKENS.md`에 고정, 변경 시 재계산.

## 타깃·포커스

- 모든 터치 타깃 ≥ 44×44 (최소 48 권장: 셔터, 저장, +/-).
- 포커스 링 2px `--line-focus`, offset 2px. `:focus-visible`만.
- 키보드로 시트·모달 탈출(ESC) + 포커스 트랩. 닫으면 트리거로 복귀.

## 스크린리더

- 견적 합계: `role="status" aria-live="polite"` + "예상 P50 47,550달러, 상한 P80 56,900달러"로 읽기.
- 신뢰도: `aria-label="신뢰도 62퍼센트, 실측 권장"`.
- 사진 `alt`: 공간+핵심 자재. 장식은 `alt=""`.
- 진행률: `aria-valuenow` 대신 "2단계, 총 5단계" 텍스트.
- 표: `caption`, `th scope`, 첫 열 `th scope="row"`.

## 색각·인지

- 상태는 색 + 도트 형태 + 텍스트 3중.
- 숫자 단위는 항상 명시(`sf`, `lf`, `ea`), 회계 반올림 규칙 고정.
- 오류는 필드 하단, 원인+해결 1문장.

## 모션·확대

- `prefers-reduced-motion` 존중.
- 200% 확대에서 가로 스크롤 없이(견적 표는 내부 스크롤 허용).
- 텍스트 간격 조정(1.5행간, 0.12자간)에서 클리핑 없음.

## 수용 테스트

`A11Y-01` axe critical 0 / `A11Y-02` 키보드 완주(촬영 제외) / `A11Y-03` 스크린리더 합계 낭독 / `A11Y-04` 200% 확대 / `A11Y-05` reduced-motion / `A11Y-06` 대비 자동 검사 CI.



## COPY-TONE.md

# COPY & TONE — 문구 규칙

## 톤

- **짧고 사실적.** 감탄사·과장("환상적인", "완벽한") 금지.
- 숫자 앞에는 조건을 둔다: "실측 전 추정", "이 지역 기준".
- 2인칭은 "내 공간"처럼 소유 중심. 회사는 "저희" 대신 주어 생략.
- 확신 등급을 문장에 반영: "~입니다"(근거 있음) / "~로 보입니다"(추정) / "확인이 필요합니다"(저신뢰).

## 금지어

`as needed`·`필요 시`·`적절히`·`합리적`·`TBD`·`추후 협의`·`대략`·`약`·`최대한`·`완벽`·`최고`·`무료!`(느낌표).

## 라벨 규칙

| 대상 | 규칙 | 예 |
|---|---|---|
| CTA | 동사 + 목적, 12자 이내 | "사진 찍기", "이 시안으로" |
| 위험 | 원인 + 대안 | "선금이 40%입니다. 15%로 낮추세요" |
| 신뢰도 | 등급 + 행동 | "추정 — 실측하면 확정됩니다" |
| 금액 | 조건 먼저, 숫자 뒤 | "실측 전 예상 P50 47,550달러" |
| 만료/시점 | 절대 날짜 | "2026-11-28 단가" |

## 영/한 병기

- 영어 원문이 법적 효력을 갖는 계약 관련 문구는 **영문 먼저, 한국어 병기**(작은 글씨).
- 앱 UI는 한국어 우선, 영어는 기술 용어(permit, lien waiver)만 괄호 병기.
- 번역 투 금지: "~에 대한", "~를 통해" 남발 대신 능동문.

## 숫자·단위

- 천 단위 쉼표, 통화 `$`, 단위는 라틴(`sf`,`lf`,`ea`).
- 백분율 정수. 금액 반올림: $1,000 미만 $50, 이상 $500.
- P50/P80은 항상 함께. 단독 노출 금지.

## 오류 카피

- 3요소: 무엇이 / 왜 / 지금 할 일. 예: "사진이 흔들렸어요. 손을 고정하고 다시 찍어 주세요."
- 사과는 1회만. "죄송합니다" 반복 금지.

## 예시 대조

| 나쁨 | 좋음 |
|---|---|
| "합리적인 가격으로 완벽한 리모델링!" | "실측 전 예상 P50 47,550달러. 항목 32개." |
| "필요 시 추가될 수 있습니다" | "배관 은폐조건 4,420달러가 P80에 포함되어 있습니다." |
| "곧 연락드리겠습니다" | "2026-12-15까지 입찰 3건을 받습니다." |



## DO-NOT.md

# DO-NOT — Houzz에서 배운 반면교사 8

각 항목: Houzz 관찰 → 왜 우리에겐 안 맞는가 → 대신.

1. **뷰포트 `width=1024` 고정**
   Houzz는 데스크톱 고정폭이다. 모바일에서 1031px를 스크롤한다(v390 실측).
   → 견적은 폰에서 끝나야 한다. **반응형 390/768/1280**, 페이지 전체 가로 스크롤 금지.

2. **거대 GNB + 3단 드롭다운**
   `Find Pros ▾ AI Software ▾ Pricing Ideas ▾`는 12개 하위 메뉴를 품는다.
   → 촬영·견적 흐름에선 GNB를 숨기고 **진행률 + 닫기**만. 데스크톱은 56px 얇은 바.

3. **사진이 화면을 지배**
   사진 상세는 사진이 70%+를 차지하고 금액이 없다.
   → 사진 아래 **항상 금액·신뢰도·근거**. 데스크톱 우측 견적 펜 고정.

4. **숨은 로그인 게이트**
   사진 `Save` 클릭 → "Sign up to unlock the full picture". 저장 전에 가입.
   → 첫 시안·요약 견적은 **무로그인**, 가입은 저장/비교 시점.

5. **저대비 보조 텍스트**
   `#8a8078`(3.86:1), `#a39e8f`(2.68:1)를 12px에 사용.
   → 캡션·수치 단위는 `--ink-400`(5.64:1) 이상, `--ink-300`은 14px+.

6. **3중 브랜드(그린+베이지+블랙)와 레거시 혼재**
   `hz-*` 312개 + `hui-*` + 그린/베이지/블랙이 한 화면에 공존.
   → 테라코타 1색 + 웜 뉴트럴만. `--brand-*` 외 원시값 직접 사용 금지.

7. **무한스크롤과 총량 부재**
   아이디어 그리드는 무한스크롤이고 합계 개념이 없다.
   → 견적은 **접기 그룹 + 고정 합계**. 스크롤해도 P50/P80이 보인다.

8. **쇼핑형 SKU 카탈로그 지향**
   `/products` 종료, 상품 태그는 잔존하지만 구매 동선이 끊겼다.
   → "이 집 기준 단가"가 먼저, 카탈로그는 근거 시트의 대체재로만.

## 보너스: 하지 말 것

- 세리프(BlackerPro)를 본문에 쓰기 — 디스플레이 전용.
- 사진 호버에만 액션 숨기기 — 터치에선 호버가 없다. 모바일은 상시 노출.
- 3px 라운드 — 사진 카드가 각져 보인다. 6/12/20 사용.
- 카드에 그림자 0 — 데이터 카드가 배경에 붙는다. `--sh-1`만.
- "Try Free" 같은 Pro 업셀을 견적 화면 상단에 — 집주인은 아직 프로가 아니다.

