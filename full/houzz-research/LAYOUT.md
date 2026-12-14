# Houzz — Layout & Responsive Model

Measured in WebKit at 1440 / 1280 / 768 / 390, with **both** a desktop UA and an iPhone UA. All numbers are `getBoundingClientRect()` / `scrollWidth` values taken from production.

---

## 1. The mobile strategy (read this first)

**Conclusion: Houzz does not have one responsive layout. It ships two layouts selected by server-side device classification, and `m.houzz.com` is gone.**

Evidence chain:

| # | Observation | Measurement |
|---|---|---|
| 1 | `m.houzz.com` no longer resolves | `curl https://m.houzz.com/` → **`000`, connection failed after 75s** |
| 2 | The `<meta name=viewport>` is **swapped per device class** | desktop UA → `width=1024`; iPhone UA → `width=device-width, initial-scale=1` |
| 3 | A device-class body class drives 85 CSS rules | `document.body.className` = `en-US hbs hz-grey-bg hz-pres-type-mobile hz-mono` under an iPhone UA. `hz-pres-type-desktop|tablet|phone|mobile|web` appear in CSS 7/34/14/85/6 times |
| 4 | The desktop home page has a literal fixed floor | `.hbs #hz-homepage .hzhp-content{min-width:1030px}` — overridden only by `body.hz-pres-type-mobile …{min-width:100%}` |
| 5 | Desktop UA at 390px overflows | home `scrollWidth 1031` vs `innerWidth 390`; pros and products `1000`; photos `517` |
| 6 | iPhone UA at 390px does not overflow | every page `scrollWidth 390`. Layout switches to a drawer, 2-col grid, masked filter row |
| 7 | Mobile-only components exist | `.hui-mobile-filter-bar__scroll`, `.hui-mobile-nav-drawer`, `.compact-footer--mobile`, `.min-[1184px]:hidden` hamburger |

So the real model is:

```
desktop/tablet UA  →  fixed ~1024px canvas, viewport meta width=1024, full desktop chrome
mobile UA          →  fluid 100% canvas, viewport meta width=device-width, drawer + compact save chips
```

A desktop browser narrowed to 390px (or an embedding webview that spoofs desktop) gets the **squashed 1024 layout with ~0.38× text** — not a responsive page. A phone gets a genuinely fluid one. That is a legacy "serve a separate mobile site by UA" strategy whose second site was folded into `www` behind a device class, rather than a rebuild into one responsive design.

### Verdict

| Criterion | Result |
|---|---|
| Single responsive layout | ✗ dual layout, UA-branching |
| Works when a desktop client is narrow (split-screen, webview, iPad Slide Over) | ✗ horizontal scroll + ~0.38× type |
| Works on a phone | ✓ (drawer, 2-col grid, 175px cards, compact 36px save chip) |
| Caching/SEO surface | 1 URL set (good) but Vary-by-UA |
| Risk | the 1030px floor is hard-coded in the home template; any new surface that forgets `hz-pres-type-mobile` inherits a desktop floor |

**Inferred intent (INFER):** the device class exists to avoid shipping the heavy desktop header JS/DOM to phones, and to preserve mature phone-specific modules (drawer, mask-scrolled facets) while `www` is migrated onto the new `hui` stack. It works; it is also the reason the same URL can render 1031px wide in a 390px box.

---

## 2. Shell dimensions

| Element | Value | Evidence |
|---|---|---|
| Header height | `76px` (`h-[76px]` / `76px` computed) | both header eras |
| Header content cap | `max-width:1920px; margin:0 auto; padding:0 24px` | `header … max-w-[1920px] mx-auto px-6` |
| Header stickiness | sticky on browse (Tailwind `sticky top-0 z-50`), **static on home/pros/products** | computed `position` per page |
| Skip link | visually hidden, first tab stop | `.hz-header__skiplinks` |
| Compact footer | `position:fixed; bottom:0; min-height:60px` (64px measured) | `.compact-footer` |
| Cookie bar | `position:fixed`, 80px, above the footer | `.cookie-consent` |
| Page side gutter | `40px` at 1440 (content 1360 of 1440) | `h1.pgbr-title` rect |
| Home hero column | `556px` wide, `max-width:1264px`, `padding:32px` | `.hero__container` |
| Home sections | full-bleed `1440px` (`hzhp-content`) | `.hzhp-content` rect |
| Pro directory | sidebar `245–246px` + results `1123px` | `aside` / results rect |
| Drawer | `330px`, `max-width:85vw`, `z-index:600` | `.hui-mobile-nav-drawer__panel` |

There is **no shared container component** — the header caps at 1920, the hero at 1264, the grid at full width, the Pro layout at 245+1123. Widths are per-template.

---

## 3. Grids

| Surface | 1440 | 1280 | 768 | 390 (mobile UA) |
|---|---|---|---|---|
| Photo grid columns | 4 | 3 | 2 | 2 |
| Photo column width | 325px | 386.7px | 334px | 175px |
| Gutter | 32px | 32px | 32px | **8px** |
| Overlay / hover CTAs | on | on | on | **off** (`display:none` <640px) |
| Save chip | 40px text chip | 40px | 40px | 36px icon-only circle |

`aspect-ratio:1/1` is enforced on `.hui-photo-card__image-wrapper` — every photo card is square regardless of the source image. `object-fit:cover` crops. `srcset` offers 180/360/550/720/1100 with a `sizes` hint of `(max-width:639px) calc((100vw - 40px)/2), 360px`, so the URL + markup both encode the 2-col phone layout.

The home page is *not* a grid: it is a stacked marketing funnel — 2-column hero (copy 556px + signup form), then full-bleed Houzz-Pro strips, then a 3-up category tile row, then the owner carousel. Photos are decoration there, not the content type.

---

## 4. Breakpoint behaviour actually observed

| Width | Desktop UA | Mobile UA |
|---|---|---|
| 1440 | 4-col grid, full nav labels, 1360px content | (n/a) |
| 1280 | 3-col grid, nav labels thin out | (n/a) |
| 1024 | header `hz-header__container--fixed` engages; hamburger present since 1184 | — |
| 768 | **1031px overflow on home**, 1000px on pros; search 312px; grid 2-col 334px | fluid; 2-col, masked facets |
| 390 | **1031 / 1000 / 517 overflow**, ~0.38× text; grid 175px; overlay off | fluid 390, drawer, 36px chips, 49% white |

Thresholds in the CSS: `639px` (grid 2→3 + overlay kill), `768px` (77 queries), `1000/1184px` (nav label collapse), `1280px` (58 queries), `1440px`, `1600px`. Plus seven legacy ad-hoc values 4-6px apart (`727/749`, `999/1000`, `1028/1068`, `1178/1184`) that no shared scale explains.

---

## 5. Page-level layouts

**Home `/`** — visitor funnel, not a gallery: `skip link → 76px header → hero (h2 32px "Powerful AI software…" + email form + 556px art) → Houzz Pro product strip → "Browse Professionals Near You" tile row → owner signup carousel → Pro upsell banner → compact footer`. `.hzhp-content` carries the 1030px floor. **No photo grid, no ideabook save on home** — the visitor home sells Houzz Pro first.

**Photos `/photos/…`** — `header → breadcrumb → h1 32px + count "1 – 20 of 1,471,686 photos" → 116px faceted filter bar → 4-col grid → pagination → fixed 60px footer`. Content 1360px of 1440. This is the densest and most token-compliant surface in the product.

**Professionals `/professionals/…`** — `header → h1 "General Contractors Near Me" 20px → 245px refinement sidebar (246×464, radio groups) → 1123px results list of pro cards → pagination → footer`. Sidebar is a borderless column, not a card.

**Products `/products`** (ecommerce index) — mostly a post-mortem page: the header + a notice. `/products/vanity-lighting` 404s with "Purchasing on Shop Houzz, operated by Cart.com, is no longer available." Category slugs exist in the markup but no product detail template is reachable.

---

## 6. Vertical rhythm

Section padding 32/40/48/64px from the token scale; block gaps 24px. The whole page reads as one continuous white sheet with 76px top chrome — there is no alternating banded background, no bordered section frames. The only full-bleed dark surfaces are the Houzz TV banner (`#143c2d`) and image heros.

## 7. Fixed-position inventory (overlap risk)

`sticky header (50)` + `fixed consent bar (—)` + `fixed footer (30)` + `drawer scrim (500)` + `drawer panel (600)`. At 390 the viewport is consumed by 76px header + 80px consent + 64px footer = **220px of 844px (26%) permanently occupied**, leaving 624px for content before scrolling. Closing the consent bar recovers 10%.

## 8. Layout verdict

| Dimension | Grade | Why |
|---|---|---|
| Desktop composition | **B** | Generous gutters, square imagery, disciplined single-column reading; hero max-width keeps line length sane |
| Small-screen composition (phone) | **B-** | Works, but 220px of chrome + 36px chips + 12px footer text |
| Small-screen composition (narrow desktop client) | **D** | 1031px canvas in a 390px box; type at ~0.38× |
| Responsive architecture | **C-** | Dual layout by UA; 1030px hard floor; 7 unreconciled legacy thresholds |
| Container discipline | **C** | Five different max-widths (1264/1920/full/245+1123/1360) with no shared primitive |
