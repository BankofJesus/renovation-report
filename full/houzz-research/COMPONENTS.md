# Houzz — Component Catalogue

26 components captured 2026-12-13 from live DOM (`outerHTML` excerpts, computed styles, forced-hover probes) and CSS rule extraction. Class names are verbatim production strings. Machine-readable twin: [`components.json`](components.json).

Screenshot evidence lives in [`screenshots/`](screenshots/) — 68 files at 1440 / 1280 / 768 / 390, mobile-UA and desktop-UA variants both included.

**Era tags** (see [`DESIGN-TOKENS.md`](DESIGN-TOKENS.md) §0): `legacy` = gen-1 LESS/Bootstrap · `hui` = gen-2 tokenised system · `tailwind_react` = gen-3 utility CSS.
**INFER** marks any reconstruction or behavioural read that was not directly captured.

---

## Index

| # | Component | Era | States documented | Shots |
|---|---|---|---|---|
| 1 | [GNB — legacy header](#1-gnb--legacy-header) | legacy | 3 | 3 |
| 2 | [Browse-route header](#2-browse-route-header) | tailwind_react | 1 | 2 |
| 3 | [Search input](#3-search-input) | legacy | 4 | 2 |
| 4 | [Search autosuggest](#4-search-autosuggest) | legacy | 3 | — |
| 5 | [Category mega-dropdown](#5-category-mega-dropdown) | legacy | 3 | 1 |
| 6 | [Photo card](#6-photo-card) | hui | 7 | 5 |
| 7 | [Photo grid](#7-photo-grid) | hui | 5 widths | 4 |
| 8 | [Browse filter bar](#8-browse-filter-bar) | hui | 5 | 2 |
| 9 | [Mobile filter bar](#9-mobile-filter-bar) | hui | 1 | 1 |
| 10 | [Mobile nav drawer](#10-mobile-nav-drawer) | hui | 2 | 2 |
| 11 | [Pagination](#11-pagination) | hui | 5 | 1 |
| 12 | [Ideabook save button](#12-ideabook-save-button) | legacy | 5 | 2 |
| 13 | [Pro card](#13-pro-card) | legacy | 3 | 3 |
| 14 | [Star rating](#14-star-rating) | legacy | 1 | 1 |
| 15 | [Modal](#15-modal) | legacy | 3 | 1 |
| 16 | [Tip bubble](#16-tip-bubble) | legacy | 3 | — |
| 17 | [Button system](#17-button-system) | legacy + hui | 8 | 2 |
| 18 | [Hero / promo carousel](#18-hero--promo-carousel) | legacy + tailwind_react | 3 | 2 |
| 19 | [Compact sticky footer](#19-compact-sticky-footer) | hui | 4 | 2 |
| 20 | [Breadcrumb](#20-breadcrumb) | hui | 1 | 1 |
| 21 | [Loading skeleton](#21-loading-skeleton) | hui | 4 | — |
| 22 | [Notification badge](#22-notification-badge) | legacy | 1 | 1 |
| 23 | [Tag input](#23-tag-input) | legacy | 3 | — |
| 24 | [Tabs](#24-tabs) | legacy | 1 | 1 |
| 25 | [Pro upsell module](#25-pro-upsell-module) | tailwind_react | 4 | 3 |
| 26 | [Cookie consent bar](#26-cookie-consent-bar) | legacy | 2 | 1 |

---

## 1. GNB — legacy header

`#houzzHeader` → `.hz-header__skiplinks > .container > a.hz-header__skip` → `.hz-header.hz-header--new-responsive.hz-header--responsive-v2.hz-header--consumer-rebranding.hz-header--visitor` → `.hz-header__container--fixed` → hamburger + logo + search + `Sign In` / `Join as a Pro`.

- Height 76px, static (not sticky) on `/`.
- Hamburger `button[aria-label="Main navigation menu"][aria-expanded]`, icon is inline SVG `aria-hidden`, 16px `viewBox`, coloured `currentColor`.
- Skip link is first in the DOM — the one unambiguously good a11y decision in the header.
- Two renderings exist for the same slot: this one and §2. Only height and whiteness match.

Shots: `home-mod-header.png`, `photos-mod-header.png`, `home-d1440-top.png`.

## 2. Browse-route header

`header.bg-white.sticky.top-0.z-50.shadow-[0_2px_16px_0_rgba(114,113,105,0.2)]` inside `#app[data-page="browse"]`. Hamburger wrapper `min-[1184px]:hidden`, menu button `aria-controls="mobile-nav-drawer"`. Height pinned `h-[76px]`, content capped `max-w-[1920px]`.

Notable: the shadow token `--shadow-md` is **re-inlined** as an arbitrary Tailwind value instead of being consumed. Same pixel result, two sources of truth.

Shots: `photos-mod-header.png`, `photos-d1440-top.png`.

## 3. Search input

```html
<div class="hz-header__search-container" data-container="Search Bar">
  <button class="hz-header__search-bar__submit hz-header__search-icon icon-font icon-magnifying_glass"
          type="submit" data-component="Search Submit" aria-label="Search"></button>
  <div compid="searchSuggest"><input type="text" readonly class="hz-header__search-bar__input"></div>
</div>
```

- 40px, background `#fbfbf9`, 36px left padding reserving the icon, placeholder `rgb(139,139,139)` (3.29:1).
- Focus: the **input** is `outline:0 none`; the wrapper carries the ring (`outline:2px solid rgba(0,0,0,0)` + offset 2px), and in the new header a `box-shadow:0 0 0 3px hsla(53,4%,43%,.6)`.
- Mobile opens a `position:fixed; height:100vh` suggestion sheet.
- Placeholder text is the only label. No `<label>`, no `aria-label` on the input.

Shots: `home-mod-header.png`, `photos-mod-header.png`.

## 4. Search autosuggest

`.hz-autosuggest__container--open > .hz-autosuggest__suggestions-container > .hz-autosuggest__section-container` with `.autoSugg` rows, `.autoSugg.selected{background:#e7e7e7}`, and a teal `.hz-auto-suggestion__clear-all`. Container radius `0 0 3px 3px` — it hangs off the field with square top corners. Shop-type sections label their left icon in teal `#007562`.

No shot captured (requires typing into a focused field).

## 5. Category mega-dropdown

`.header-nav-dropdown-menu{display:none→block; top:42px}`, radius 0, `1px #e6e6e6`, hover rows `#f0f0f0`. Active room adds `border-top:3px solid #007562` to the menu title plus a white→`#e6e6e6` border trick so the panel welds to the nav.

Hover-only: no focus/keyboard handler was found on the trigger (**INFER**: keyboard users must go through the hamburger drawer instead).

Shot: `home-gnb-panel-1440.png`.

## 6. Photo card

```html
<div class="hui-photo-card hui-photo-card--visitor">
  <div class="hui-photo-card__image-wrapper">
    <img class="hui-photo-card__image" srcset="…w180/360/550/720/1100…"
         sizes="(max-width:639px) calc((100vw - 40px)/2), 360px" width="550" height="550"
         alt="The Beach House" loading="eager" fetchpriority="high">
    <div class="hui-photo-card__overlay">
      <span class="hui-photo-card__title">The Beach House</span>
      <div class="hui-photo-card__ctas hui-photo-card__ctas--visitor">
        <button class="hui-photo-card__save-btn hui-photo-card__save-btn--visitor"
                aria-label="Save Photo">Save</button>
      </div>
    </div>
  </div>
</div>
```

| State | Behaviour |
|---|---|
| rest | `aspect-ratio:1/1`, radius 4px, placeholder `#f0eee8`, overlay `opacity:0`, **no shadow** |
| hover | overlay `opacity:1` over 200ms, scrim `linear-gradient(0deg,rgba(0,0,0,.4),transparent 50%,rgba(0,0,0,.4))`, Save chip fades in centred |
| save chip | `#222` fill, white 16px/600, 40px, radius 4px, `--shadow-raised`; hover → `--shadow-md` |
| sponsored | overlay permanently `opacity:1`, bottom-only gradient, `.hui-photo-card__sponsored-label` grey |
| mobile ≤639px | overlay `display:none`; only `.hui-photo-card__save-btn--compact` (36×36 circle, `font-size:0`) remains |
| reduced motion | `transition:none` |

**The card is not a link.** No `href`; click is JS. Only Save is a real control — which is why the whole grid taps into the signup gate (see [`A11Y-UX.md`](A11Y-UX.md) §5).

Shots: `photos-mod-card.png`, `photos-mod-card-hover.png`, `photos-card-hover-state.png`, `photos-grid-scrolled.png`, `photos-m390-card-compact.png`.

## 7. Photo grid

4×325px @1440 · 3×386.7px @1280 · 2×334px @768 · 2×175px @390. Gutter 32px at wide, 8px on phone. No card chrome, no shadows, square corners on the tile, 4px only on the image itself.

Shots: `photos-d1440-top.png`, `photos-d1280-top.png`, `photos-t768-top.png`, `photos-m390-mobileua-top.png`.

## 8. Browse filter bar

`.browse-filter-bar` (116px total) → `__controls` (50px) → `__filters` (single non-wrapping row, `overflow-x:auto`, hidden scrollbar, 2872px of content in 1235px) → `.faceted-filters__pill` / `details.faceted-filters__multi-select`.

Pill: 34px, white, `1px solid #dfdace`, radius 4px → hover beige-100 + black border → active `.faceted-filters__pill--active` beige-200 + black border. Panel: `shadow-md`, `max-height:280px`, 40px option rows, 16px checkbox that fills black with a white tick.

Announcements are correct: `<div class="hui-filter-bar-client__sr-status" role="status" aria-live="polite" aria-atomic="true">`. `<details>/<summary>` gives free keyboard support. Targets are 32-34px.

Shots: `photos-mod-filterbar-v2.png`, `photos-d1440-top.png`.

## 9. Mobile filter bar

`.hui-mobile-filter-bar__scroll` — same pills, one swipeable row, `mask-image:linear-gradient(90deg,#000 calc(100% - 40px),transparent)`. The fade is the entire "there is more here" signal; the scrollbar is hidden.

Shot: `photos-m390-filterbar.png`.

## 10. Mobile nav drawer

`.hui-mobile-nav-drawer` with `--hui-mobile-nav-drawer-width:330px`; `__scrim` at `z-index:500`, `__panel` at `z-index:600` with `box-shadow:var(--shadow-modal)`, `max-width:85vw`, header row holding logo / search / close at 24px.

Measured open panel: 330×768, shadow `rgba(0,0,0,.2) 0 6px 20px 0`.

Shots: `photos-m390-drawer.png`, `home-m390-menu-open.png`.

## 11. Pagination

`nav.hui-pagination[aria-label="Pagination"]` with `a.hui-pagination__page` + `--active[aria-current="page"]`, 32px, radius 4px, hover beige-200, active beige-400. A floating variant `.hui-pagination-vertical` (white pill, `--shadow-lg`, 49×117) exists for full-bleed galleries.

Shot: `photos-mod-pagination.png`.

## 12. Ideabook save button

Two generations of the retention action:

- legacy `button.hzBtn.greenbutton > span.button-label` — teal fill, white label, `.hz-liked` flips colour/border to teal, `.counter-bubble` shows the ideabook count.
- grid `button.hui-photo-card__save-btn[aria-label="Save Photo"]` — see §6.

Liked state is **colour-only**; no `aria-pressed` was found (**INFER**).

Shots: `photos-card-hover-state.png`, `photos-mod-card-hover.png`.

## 13. Pro card

`section.hzui-carousel.pro-card-carousel` → slider (`translateX`) → `div.pro-card-carousel__slide[role="group"][aria-roledescription="slide"][aria-hidden]`. Card 368×207, **radius 0**, name + rating + badges below. Carousel carries `aria-roledescription="carousel"` and `aria-live="polite"`.

Shots: `pros-mod-card-v2.png`, `pros-mod-list.png`, `pros-d1440-top.png`.

## 14. Star rating

```html
<span class="hz-star-rating">
  <span class="hz-star-rating-stars text-primary">
    <span class="sr-only">Average rating: 5 out of 5 stars</span>
    <span class="hz-star-rate__rating-number" aria-hidden="true">5.0</span>
    <span class="icon-font icon-star hz-star-rate hz-star-rate--half-filled"></span>
  </span>
</span>
```

Amber `#ffbe28` applied via `:after` pseudo-element with `1.5em` glyphs; half/quarter variants clip it. Numeric `sr-only` duplicate means AT never depends on the glyphs.

Shot: `pros-mod-card-v2.png`.

## 15. Modal

`.hz-modal > .hz-modal__mask + .hz-modal__container > .hz-modal__frame` — frame white, radius 6px, `box-shadow:0 6px 12px rgba(0,0,0,.36)`, 16px padding, close `#ababab` at `right:0; top:-8px` with `box-shadow:0 0 0 2px #007562` on focus. Enters translate `top:70%→50%` with `cubic-bezier(.165,.84,.44,1)` over 150ms. Mobile variant is full-bleed (`radius:0; height:100%`).

Shot: `photo-detail-1440.png`.

## 16. Tip bubble

`.hzBubble` + directional `.north/.south/.east/.west` CSS triangles (8px), white body, radius 3px, close `#007562`. Used by `#savePhotoTip` / `#ideaBookTip` with an 80px glyph. No `role="tooltip"`.

## 17. Button system

Legacy `btn` / `btn-primary` (teal `#007562`) / `btn-secondary` / `btn-black` / `btn-link` / `greenbutton` — **but the header and hero CTA that actually ship are `btn btn-primary` painted `#222` with a 4px radius** (measured live), so teal is no longer the button colour in practice.

The `hui-button` layer is the healthiest component in the codebase: it declares its whole state matrix as scoped custom properties (`--btn-bg`, `--btn-bg-hover`, `--btn-outline-fg`, `--btn-bg-disabled`…) with `--theme-*` modifiers, `:focus-visible{outline:2px solid var(--color-focus-ring); outline-offset:2px}` and a loading dot state.

Shots: `home-mod-cta-form.png`, `home-d1440-top.png`.

## 18. Hero / promo carousel

`.hz-banner-container` (empty on `/`), `.br-landing__carousel-container` → `.carousel-item` → `.carousel-item__photo-container` + `.carousel-item__headers` + `.carousel-item__play-button`. Copy is real text over a scrimmed photo (never baked into the image). Home hero: `section.hero__container > h2.hero__form-header` at 32px/700.

Shots: `home-mod-hero-v2.png`, `home-d1440-top.png`.

## 19. Compact sticky footer

`footer.compact-footer{position:fixed;bottom:0;min-height:60px;border-top:1px solid beige-300}` → `nav.compact-footer__nav > ul.compact-footer__flat-list` → `li.compact-footer__item` with `|` separators injected by `:before`, 12px/700/`letter-spacing:.5px` caps, `line-height:60px`. Privacy and country are `<details>` menus opening **upward** with `--shadow-lg`.

It is 60px tall with ~24px links, permanently covers the last grid row, and appears on every browse page instead of a sitemap footer.

Shots: `photos-mod-footer-v2.png`, `photos-footer-1440.png`.

## 20. Breadcrumb

`.hui-browse-breadcrumbs > a.hui-browse-breadcrumbs__link` — 24px tall inline links, subtle colour. No `aria-label="Breadcrumb"` on the wrapper and no `aria-current` on the tail (**INFER** from the captured markup).

Shot: `photos-mod-breadcrumbs.png`.

## 21. Loading skeleton

`.hz-browse-skeleton` with purpose-shaped blocks (`--all-filters` 109×32, `--facet` 96×34, `--chip` radius-full, `--sort` 150×20, `--count` 170×20) and a `linear-gradient(90deg,beige-100 25%,beige-200 50%,beige-100)` shimmer at 1.8s, or `placeholderFlash 1s linear infinite` for `.hz-loading-placeholder--animated`. `prefers-reduced-motion` kills the animation.

The blocks reproduce the real component dimensions — the skeleton is a genuine layout contract, not a generic grey box.

## 22. Notification badge

`.hz-notification__count{position:absolute; left:23px; top:15px; height:17px; min-width:17px; border-radius:17px; background:#007562; color:#fff}`. Unread rows use beige-200/300 fills.

Shot: `home-mod-header.png`.

## 23. Tag input

`.hzui-tags-input__tag` — olive `#cde69c` fill, `#a5d24a` border, radius 2px, removal via `:before{content:" ×"}`, suggestion highlight `#cbe290`. The only olive-green surface on the site.

## 24. Tabs

`.hzui-tabs__label--active{border-bottom:3px solid #007562}` (black under `hz-mono`). No `role="tablist"`/`role="tab"` on the captured classes (**INFER**).

Shot: `photos-d1440-top.png`.

## 25. Pro upsell module

`.visitor-home-owner-pro-signup` / `.home-owner-carousel__wrapper` with a 42px `home-owner__header`, an email `form.pro-signup__input.fs-mask`, `button.btn.btn-primary.pro-signup__email-btn` and an 11px `#ababab` legal line. Sits beside a `google-one-tap-inline-signup-v2-module`.

Shots: `home-mod-cta-form.png`, `home-d1440-top.png`, `state-signup-gate-1440.png`.

## 26. Cookie consent bar

`.cookie-consent.cookie-consent--animate-in{position:fixed}` — 80px, overlays the fixed footer and the bottom grid row until dismissed.

Shot: `photos-d1440-top.png`.

---

## Cross-component observations

1. **Three class dialects in one DOM.** `sc-<hash>` styled-components wrap `hui-*` BEM inside `#app[data-page="browse"]`; the header itself is Tailwind. Any clone must pick one.
2. **State coverage is genuinely thorough where `hui` owns the component** (hover, focus-visible, disabled, reduced-motion, sponsored, compact) — and absent where legacy owns it (no `:focus-visible` on the legacy nav, no disabled styling on save).
3. **Only two components put a shadow at rest** (modal frame, floating chips). Everything else is flat until hovered.
4. **Radius is a component-level constant, not a theme value**: images/buttons 4px, pills `9999px`, Pro cards 0, legacy modals 6px, legacy tooltips 3px, tag chips 2px.
5. **Every component has an offline/slow path** (skeleton blocks with real dimensions, `#f0eee8` image placeholder) — the loading posture is more mature than the focus posture.
