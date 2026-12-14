# Houzz — Design Token Inventory

Evidence-based extraction from `houzz.com` (US), 2026-12-13.
Raw source: [`raw/theme.css`](raw/theme.css), [`raw/consumer_5fa4b4a550da5b812849.css`](raw/consumer_5fa4b4a550da5b812849.css), [`raw/photos-bundle-*.css`](raw/) (838 KB harvested), plus live `getComputedStyle` probes in WebKit.
Machine-readable twin: [`tokens.json`](tokens.json) — **76 tokens**, all with `evidence.selector` + `evidence.file`.

> **Do not read this as a tidy token library.** Houzz is mid-migration across three styling generations that disagree with each other (see §0). The inventory documents *what ships*, including the contradictions, because those contradictions are the design voice. Where a value only exists because of a visual observation, it is marked **INFER**.

---

## 0. The three styling generations (this is the headline finding)

| # | Generation | Signature | Token discipline | Why it exists |
|---|---|---|---|---|
| 1 | **Legacy LESS/Bootstrap** (`houzz-bootstrap.less`, `houzzTheme`) | `#houzzHeader .hz-header .header-nav-dropdown-menu`, `.hbs .btn-primary`, `hzBtn`, `greenbutton` | **None.** Raw hex, 3px radii, 5/10/25/30/35px spacings, `cubic-bezier(.165,.84,.44,1)` | The 2012-2020 consumer + Pro product |
| 2 | **`hui` design system** | BEM classes `hui-photo-card__save-btn`, `faceted-filters__pill`, `compact-footer`, `hui-mobile-nav-drawer` | **Full**: a 297-declaration `:root` layer, `--spacing-*`, `--radius-*`, `--shadow-*`, `--z-index-*` | The 2024-2026 rebuild; the only place tokens are honoured |
| 3 | **Styled-components + Tailwind** | `sc-62xgu6-0 cYgEZl`, `bg-white sticky top-0 z-50`, `shadow-[0_2px_16px_0_rgba(114,113,105,0.2)]`, `rounded-hui-md` | **Bypassed** — arbitrary values re-inline token literals | React browse/marketing app velocity |

Consequences visible in production today:

- Primary button is **black `#222`** in the current header and hero (`btn btn-primary {background:#222}`), while `--color-brand-primary` is **lime `#4dbc15`** — the lime is now a *brand* colour, not a *CTA* colour.
- The teal `#007562` that users associate with Houzz survives **only in generation 1**: link hovers, `btn-primary` in the legacy bundle, notification badges, checkbox ticks, focus rings.
- The Tailwind header re-inlines the beige-tinted shadow instead of `var(--shadow-md)`.
- A whole parallel theme switch exists as a body class: `body.hz-mono { … }`. The visitor pages ship `body.hz-mono` **on by default**; it re-points badges, buttons and links from teal to black/amber/red (`body.hz-mono .hz-badge--mp{background:#ffbe28}`). **`hz-mono` is the migration switch, and it is currently the default.**

**Reproduction rule if you clone this:** pick generation 2 (`hui`) and treat its `:root` as the contract; do not clone generation 1's hex. The 297 `:root` declarations are real and coherent — they are simply not the code path most visible surfaces take.

---

## 1. Colour

The full declared palette is 101 `--palette-*` steps × 9 hues + an 11-step warm neutral (`beige-100…1100`) + a legacy grey (100…1100). Saturated hues exist, but the visible composition is **white canvas + warm beige neutrals + black ink**, with saturation rationed to five roles: teal (legacy brand), lime (brand), amber (stars/sale), red (danger), blue+purple (AI only).

### 1.1 Brand

| Token | Value | Var | Evidence (selector · file · hits) | Live contrast | INFER / note |
|---|---|---|---|---|---|
| `color.brand.primary` | `#4dbc15` | `--color-brand-primary` | `:root{--color-brand-primary:#4dbc15}` · consumer · 1 def / 8 refs | **2.46:1** on white ✗ | Declared brand; almost never behind white text |
| `color.brand.legacy_teal` | `#007562` | — | `.hbs .btn-primary` · theme · 61 hits; `.hz-notification__count` · consumer | 5.64:1 ✓ | The green users actually see |
| `color.brand.teal_hover` | `#006353` | — | `.hz-circle-loader{linear-gradient(0deg,#006353 …)}` · consumer · 36 hits | — | Pressed teal |
| `color.brand.deep_forest` | `#143c2d` | — | `.hbs .homepage-houzz-tv-banner-small` · consumer · 7 hits | — | Only large dark-green fill |

### 1.2 Ink & neutrals (the real palette)

| Token | Value | Var | Evidence | Contrast on white | Note |
|---|---|---|---|---|---|
| `color.neutral.ink` | `#222` | `--color-neutral-black` | 253 raw hits; 142 `var()` refs | 15.91:1 | Text **and** CTA fill |
| `color.neutral.white` | `#fff` | `--color-neutral-white` | 299 raw hits; 108 refs | — | Canvas + card surface |
| `color.neutral.beige_100` | `#fbfbf9` | `--color-neutral-beige-100` | 21 refs; live search-input background | — | Section wash |
| `color.neutral.beige_200` | `#f8f6f2` | `--color-neutral-beige-200` | 23 hits; `--background-tertiary` | — | Hover / active pill |
| `color.neutral.beige_300` | `#f0eee8` | `--color-neutral-beige-300` | `.hui-photo-card__image-wrapper{background:…}` · 25 refs | — | **Photo placeholder** before load |
| `color.neutral.beige_400` | `#e8e5dc` | `--color-neutral-beige-400` | `--border-line-divider` · 15 refs | 1.69:1 | Hairlines, pagination active |
| `color.neutral.beige_500` | `#dfdace` | `--color-neutral-beige-500` | `--border-primary-default` · 32 refs | 1.39:1 | **Every** control border |
| `color.text.secondary` | `#55544e` | `--content-secondary` | 9 refs | 7.6:1 ✓ | Body copy |
| `color.text.subtle` | `#a39e8f` | `--content-deemphasized` | 13 refs; `.compact-footer__link` | **2.68:1 ✗** | Metas, counts, footer |

The beige ladder is the most distinctive part of the system: `#fbfbf9 → #2b2b28` is a *warm* neutral ramp, so even the greys are documented as "beige". Nothing on the site is a true `#f5f5f5`-class cool grey except the legacy bootstrap greys.

### 1.3 Semantic & feedback

| Token | Value | Var | Evidence | Contrast | Note |
|---|---|---|---|---|---|
| `color.feedback.star` | `#ffbe28` | `--color-feedback-star-filled` | `.hbs .hz-star-rate` · 9 hits | — | Stars, sale badge |
| `color.semantic.danger` | `#d73417` | `--color-danger-default` | `.hz-badge--mp` · 21 refs; sale tabs · 14 | 4.78:1 ✓ | Errors, discounts |
| `color.semantic.success` | `#4dbc15` | `--color-semantic-success` | `.hbs .alert-success` · 3 | 2.46:1 | Same lime |
| `color.semantic.info` | `#0066c3` | — | trade-showroom nav links · 53 hits | — | Legacy blue; not in `:root` |
| `color.automate.ai` | `#275ee7` / `#512bab` | `--color-automate-blue/-purple` | `--content-ai` gradient · 30 refs | — | **Reserved for AI only** |
| `color.overlay.photo_scrim` | `linear-gradient(0deg,rgba(0,0,0,.4) 0,transparent 50%,rgba(0,0,0,.4))` | — | `.hui-photo-card:not(--sponsored) .hui-photo-card__overlay` | — | Verified live at `opacity:1` on hover |
| `color.overlay.modal` | `rgba(0,0,0,.5)` | `--color-overlay-dark` | `:root` | — | Backdrop |

### 1.4 Colour rules inferred (INFER)

1. Never put white on lime → 2.46:1. Lime surfaces always carry `#222` text.
2. Saturation is a *signal*, not decoration: amber = rating/sale, red = discount, blue/purple = AI, teal = historical brand. Greens do not compete with photography.
3. Photo scrims are the only place a 40%-black gradient is allowed; UI surfaces themselves stay flat.

---

## 2. Typography

Four live families, with a hard generational split:

| Role | Stack | Evidence | Status |
|---|---|---|---|
| Current sans | `Figtree, Helvetica Neue, Helvetica, Arial, sans-serif` | 46 `var(--font-sans)` refs; 6 self-hosted `@font-face` (400/500/600 + italics, `font-display:swap`) | Computed body font on **all four** audited pages |
| Legacy sans | `"museo-sans","Helvetica Neue",…` | `#houzzHeader .hz-header` · theme · 8 hits | Header/nav, legacy cards |
| Legacy hero sans | `proxima-nova` | 5 `@font-face` | Wins on visitor-home hero (`body` computed on `/`) |
| Display serif | `BlackerPro, Georgia, serif` | `--font-serif` + 6 faces | Editorial/CMS headlines |
| Icons | `Houzz-Glyphs`, `Houzz-Icon-Glyphs` | 2 `@font-face` | `hzi-*` glyphs, being replaced by inline SVG |

Type scale (declared, `:root`): `12 / 14 / 16 / 18 / 20 / 24 / 28 / 32 / 40 / 48px` as `--font-size-tiny → --font-size-mega-plus`. Line-heights are pixel-locked pairs (`16/24`, `32/36`, `40/44`).

| Metric | Value | Evidence | Note |
|---|---|---|---|
| Body size | `16px` | 139 raw hits; `.hui-photo-card__title` uses `var(--font-size-small)` = 16px | Nothing smaller than 16 except meta |
| Meta / UI micro | `12px`–`14px` | `--font-size-tiny` 15 refs; `.compact-footer__item` | 12px caps in the footer |
| Browse H1 | `32px / 700` | `h1.pgbr-title` | + 20px SEO sub-head |
| Marketing H2 | `32px / 700` (home hero), `24px` section heads | live computed on `/` | |
| Weights | `400 / 500 / 600 / 700` | `--font-weight-*`; 600 is the workhorse (52 refs) | |
| Tracking | `0.5px` — and *only* on the 12px bold footer bar | `.compact-footer__item{letter-spacing:.5px}` |  **INFER** the site-wide rule is "no tracking except caps micro-type" |
| Numeral width | tabular for counts/pagination | visual, `1 – 20 of 1,471,686 photos` | **INFER** |

---

## 3. Spacing

Declared scale is a strict 4px grid: `0/4/8/12/16/20/24/32/40/48/64/80`. Frequency of `var()` refs: `--spacing-2` **109**, `--spacing-4` **91**, `--spacing-3` **65**, `--spacing-1` **56**, `--spacing-6` **29**, `--spacing-8` **15**.

| Step | Var | Typical use | Evidence |
|---|---|---|---|
| 4px | `--spacing-1` | icon-to-label | 56 refs |
| 8px | `--spacing-2` | CTA gap, pill gap, option padding | `.hui-photo-card__ctas{gap:var(--spacing-2)}` |
| 12px | `--spacing-3` | card title inset, pill padding | `.hui-photo-card__title{left:var(--spacing-3)}` |
| 16px | `--spacing-4` | page/block gutter, footer padding | `.compact-footer{padding:0 var(--spacing-4)}` |
| 24px | `--spacing-6` | 24×24 icon buttons | `.hui-mobile-nav-drawer__close{height:var(--spacing-6)}` |
| 32px | `--spacing-8` | grid gutter at ≥1440 (measured) | computed grid `column-gap:32px` |
| 40/48/64/80 | `--spacing-10…20` | section rhythm | `:root` |

**Legacy off-grid:** `5px, 10px, 15px, 25px, 30px, 35px` still ship (`.hbs .hzui-tags-input{padding-top:5px}`). Any faithful clone must not "fix" these into the 4px grid — the old screens depend on them.

---

## 4. Radius

| Token | Value | Var | Evidence | Where |
|---|---|---|---|---|
| `radius.none` | `0` | `--radius-none` | 29 hits | Drawer panels, Pro cards, mobile sheets |
| `radius.sm` | `2px` | `--radius-sm` | `.hz-loading-placeholder` | Checkbox, tag, placeholder |
| `radius.md` | `4px` | `--radius-md` | **44 refs**; `.hui-photo-card__image-wrapper` | The house radius |
| `radius.lg` | `8px` | `--radius-lg` | `.hbs .cms-product-card` | Big cards |
| `radius.xl` | `16px` | `--radius-xl` | 6 refs | Feature panels |
| `radius.full` | `9999px` / `50%` / `200px` | `--radius-full` | 20 refs; search field `border-radius:200px`; nav pill `53px` | Round buttons, avatars |
| `radius.legacy_3px` | `3px` | — | 91 raw hits (dialogs, tooltips, header search) | Slightly squarer old default |

Rule of thumb the CSS enforces: **images and buttons = 4px. Photo tiles themselves are square-cornered** (the radius lives on `.hui-photo-card__image-wrapper`, not a card chrome). Pills exist only for search, floating buttons and the nav tab.

---

## 5. Shadows

All UI shadows except the modal use **beige-tinted ink** `hsla(53,4%,43%,…)` or `hsla(45,9%,64%,…)` — never neutral black. That single choice is why the pages read warm rather than grey.

| Token | Value | Var | Evidence |
|---|---|---|---|
| `shadow.sm` | `0 0 8px hsla(53,4%,43%,.15)` | `--shadow-sm` | 3 refs |
| `shadow.md` | `0 2px 16px hsla(53,4%,43%,.2)` | `--shadow-md` | `.hui-photo-card__save-btn:hover` · 13 refs |
| `shadow.lg` | `0 4px 20px hsla(53,4%,43%,.3)` | `--shadow-lg` | `.compact-footer__country-menu` · 10 |
| `shadow.raised` | `0 2px 8px hsla(45,9%,64%,.3)` | `--shadow-raised` | white chips over photos · 7 |
| `shadow.modal` | `0 6px 20px rgba(0,0,0,.2)` | `--shadow-modal` | modal frame |
| `none` (default) | — | — | `.hui-photo-card` computed `box-shadow:none` |

Anti-pattern the code enforces: **cards never rest with a shadow.** Elevation appears only on hover, and only on the floating chips.

---

## 6. Z-index

Declared, 7 steps: `-1 / 30 / 50 / 500 / 600 / 610 / 620` (`--z-index-hide|backdrop|modal|popover|tooltip`). Live drawer panel measured at `z-index:600`, footer at `30`, Tailwind header at `50`. Legacy has unbounded ad-hoc values (`hzBubble` = 888), so a clone should adopt the 7-step scale and ignore the legacy 888/999s.

## 7. Breakpoints

Declared: `480 / 768 / 1280 / 1600`. Actually used: `768px` (77 queries), `1280px` (58), `639px` (13, photo grid 2→3 col + overlay kill), `1184px` (8, hamburger collapse), plus seven legacy thresholds 4-6px apart (`727/749`, `999/1000`, `1028/1068`).

**But breakpoints are not the mobile mechanism** — see [`LAYOUT.md`](LAYOUT.md) §4. That is device-class driven.

## 8. Motion

`100/200/350ms` with `cubic-bezier(.4,0,.2,1)` (83 refs), plus a legacy overshoot curve `cubic-bezier(.165,.84,.44,1)` on modal enters. `prefers-reduced-motion:reduce` turns off overlay, card and skeleton animation — the reduced-motion support is **better than the rest of the a11y posture** (see [`A11Y-UX.md`](A11Y-UX.md)).

---

## 9. Token-level verdict

| Dimension | Grade | Why |
|---|---|---|
| Declared contract | **A** | 297 `:root` declarations, 4px grid, 7-step z-scale, reduced-motion branch, beige-tinted elevation |
| Contract adoption | **D** | 356 `var()` refs coexist with 253 raw `#222` and 299 raw `#fff` hits; Tailwind re-inlines literals; three palettes in one DOM |
| Semantic naming | **C** | The beige ladder is honest and role-based; but `--content-deemphasized` at 2.68:1 and lime-as-"primary-success-brand" creates a triple duty |
| Documentation | **F** | Zero comments, no versioning, no published spec; tokens discoverable only by mining compiled CSS |

**40+ token acceptance:** 76 tokens across 8 categories, every one with a source selector. Full machine-readable set: [`tokens.json`](tokens.json).
