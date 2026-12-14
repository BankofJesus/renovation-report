# Houzz — Accessibility & UX State Audit

Measured on home / photos / professionals / products at 1440 and 390, from DOM audits, `getComputedStyle`, Tab-order probes and contrast maths on the actual token values. **Grading is against WCAG 2.2 AA.**

Headline: **the newest layer (`hui`) is meaningfully accessible; the legacy shell and the home template are not.** Landmarks, headings and focus rings regress exactly where the old header and marketing templates own the page.

---

## 1. Scorecard

| Area | Result | Grade |
|---|---|---|
| Colour contrast (body/CTA) | primary text 15.91:1, white-on-teal CTA 5.64:1 pass; de-emphasised text 2.68:1 and white-on-lime 2.46:1 fail | **C** |
| Focus visibility | `hui` uses `:focus-visible{outline:2px solid var(--color-focus-ring)}`; **legacy nav/carousel buttons have no ring** (`outline:3px none`) ; search input `outline:0px none` | **D** |
| Landmarks / headings | photos page has `main`, 4 `nav`, `footer`, one `h1`; **home has no `main`, no `nav`, no `footer`, no `h1`** | **D** |
| Alt text | 0 missing `alt` in final pass across 361 audited images (a mid-load snapshot of the professionals page caught 31 lazy `<img>` still without `alt`); 70/131 (home) and 42/82 (photos) are `alt=""` decorative — appropriate for pure-inspiration tiles | **A-** |
| Touch targets | **168 of 460** (37%) interactive elements at 390 are <40px: pills 34, chips 32, footer links 24, "Not now" 24 | **D** |
| Keyboard operability | save/filter/like are real `<button>`; **photo cards are `div`s with JS click (no `href`)**; mega-menu is hover-only | **D** |
| Live regions | filter changes announced via `role="status" aria-live="polite" aria-atomic="true"` | **A** |
| Reduced motion | honoured for overlays, cards, skeleton shimmer | **A** |
| Loading states | purpose-shaped skeletons matching real component dimensions | **A** |
| Empty / error states | empty search degrades to an unrelated result page; dead shop 404 is a prose apology | **D** |
| Robot/screen-reader semantics for ratings | numeric value duplicated in `sr-only` | **A** |

---

## 2. Contrast (computed from the real token values)

| Pair | Ratio | AA normal | AA large | Verdict |
|---|---|---|---|---|
| `#222` on `#fff` (body) | **15.91** | ✓ | ✓ | |
| `#222` on `#f0eee8` (on surface) | 13.71 | ✓ | ✓ | |
| `#55544e` on `#fff` (secondary) | 7.6 | ✓ | ✓ | |
| `#007562` on `#fff` (teal link) | 5.64 | ✓ | ✓ | |
| `#fff` on `#007562` (teal CTA) | 5.64 | ✓ | ✓ | |
| `#2e7d0e` on `#fff` (brand text) | 5.18 | ✓ | ✓ | |
| `#727169` on `#fff` (beige-800) | 4.9 | ✓ | ✓ | borderline pass |
| `#fff` on `#d73417` (danger CTA) | 4.78 | ✓ | ✓ | |
| `#f4482a` on `#fff` (danger hover) | 3.62 | ✗ | ✓ | fails at 16px |
| `#8b8b8b` on `#fbfbf9` (**search placeholder**) | 3.29 | ✗ | ✓ | placeholder is the only label |
| `#a39e8f` on `#fff` (**`--content-deemphasized`**) | **2.68** | ✗ | ✗ | counts, metas, footer links |
| `#fff` on `#4dbc15` (**brand lime**) | **2.46** | ✗ | ✗ | any white-on-lime breaks |
| `#ababab` on `#fff` (search icon, legal copy) | 2.3 | ✗ | ✗ | 11px legal terms |
| `#dfdace` on `#fff` (control border) | 1.39 | ✗ | — | 1.4.11 non-text: control borders below 3:1 |
| `#cec7b5` on `#fff` (disabled) | 1.69 | ✗ | — | |

**The pattern:** Houzz is safe at the top of the ramp (`#222`, `#55544e`, teal) and unsafe in the de-emphasised third: counts, placeholders, footer links, legal copy, disabled states, and every control border. `--content-deemphasized` is used 13 times as a *text* colour at 2.68:1.

## 3. Focus

| Element | Focus treatment | Evidence |
|---|---|---|
| `hui` buttons/cards/pills | `outline:2px solid var(--color-focus-ring)` + `outline-offset:2px` | `.hui-photo-card__save-btn:focus-visible` |
| search input | `outline:0px none` on the input; wrapper carries `outline:2px solid rgba(0,0,0,0)` (transparent!) | computed |
| legacy carousel arrow `btn-link` | **`outline:3px none`, `box-shadow:none`** — invisible | 3× Tab then `getComputedStyle` |
| legacy modal close | `box-shadow:0 0 0 2px #007562` | `.hz-modal__header-close:focus` |
| header links (new) | `box-shadow:0 0 0 3px hsla(53,4%,43%,.6); outline:none` | `body.hz-mono .hz-primary-header__container …:focus-visible` |

So focus is a **postcode lottery**: three different treatments, one of which is nothing. `--color-focus-ring` (`hsla(53,4%,43%,.6)`) at 60% opacity over beige hairlines is faint even where it does apply.

## 4. Structure & semantics

| Page | `<header>` | `<nav>` | `<main>` | `<footer>` | `h1` | focusables | aria-labels |
|---|---|---|---|---|---|---|---|
| `/` (home) | 1 | **0** | **0** | **0** | **none** | 349 | 83 |
| `/photos/…` | 1 | 4 | 1 | 1 | "Bathroom Ideas" | 591 | 205 |
| `/professionals/…` | 0 | 0 | 1 | 0 | "General Contractors Near Me" | 622 | 153 |
| `/products` | 0 | 0 | 0 | 0 | (long sentence) | 177 | 43 |

- **Home has no `h1` at all** and wraps everything in `<div class="hzhp-content">`; heading order starts at `h2` ("Powerful AI software for construction and design"). Landmark navigation is useless there.
- Products is a dead-end page with a sentence as `h1` and no landmarks.
- 4 `nav`s on the photos page is the good case, but one of them is the footer list.
- Skip link exists on every page (`a.hz-header__skip` → `#skip-to-main`) and comes first in the tab order. This is the single strongest a11y feature and it is undermined by the missing `main` on home.
- 591–622 focusable nodes on browse/directory: Tab-only traversal is impractical without a skip-to-filter.

## 5. Interaction semantics (the big UX/a11y fault)

**The photo card is not a link.** Captured markup has no `href` — the click is bound in JS, and for a logged-out visitor the handler **navigates to a signup wall**:

`/photos/…` → click a card → `https://www.houzz.com/signup/t=201/m=41/u=<base64 of the page>/s=YnJvd3NlUGhvdG9z`

Consequences:

1. No middle-click / ⌘-click / "copy link address" for photos.
2. Opening a photo *always* costs a signup interstitial for visitors; the `u=` parameter exists to return you to browse afterwards.
3. The only keyboard-reachable control in the tile is the 40px "Save Photo" button, which is also a signup prompt for visitors — so keyboard users can never open the photo itself.
4. `aria-label="Save Photo"` is present (good), but there is no `aria-pressed` when saved (**INFER**; liked state is colour-only via `.hz-liked`).

Filters do this better: `<details>/<summary>` for multi-selects and a `role="status"` live region for announcements.

## 6. Touch targets

| Element | Size | Delta |
|---|---|---|
| Filter pills | 34px | -10 |
| All Filters button | 32px (109×32) | -12 |
| Pagination | 32×32 | -12 |
| Drawer close / search | 24×24 | -20 |
| Footer links | ~24px tall, 12px text | -20 |
| "Not now" (app promo) | 24px | -20 |
| Save chip (text) | 40px | -4 |
| Save chip (mobile compact) | 36×36 | -8 |

168 of 460 interactive elements (37%) fall under 40px at 390. Nothing in the system reaches the 44px comfortable floor on touch.

## 7. Loading, empty and error states

| State | Behaviour | Verdict |
|---|---|---|
| Grid loading | skeleton blocks with the *real* component sizes (`--all-filters` 109×32, `--facet` 96×34, `--chip` full-radius) + 1.8s shimmer; beige image placeholder behind photos | **good** — the skeleton is a layout contract |
| Reduced motion | shimmer and transitions off | **good** |
| Zero-result search | returns the normal result shell; query echoed as a removable chip; no tailored "no matches" empty state, no suggestions | **poor** |
| Shop 404 | prose page: "Purchasing on Shop Houzz, operated by Cart.com, is no longer available." No `main`, no recovery modules besides three links | **poor** |
| Signup gate | full-page interstitial with return param; no "continue browsing" dismiss | **poor** for exploration |
| Error boundary | `.hz-error-boundary-container` + `.hz-header-1` (25px) exist | present, unseen |
| Partial failure | autosuggest has its own container; no inline retry affordances found | unknown |

## 8. Consent/overlay interference

The `.cookie-consent` bar is `position:fixed` and 80px tall, sitting above the equally `fixed` 60px `.compact-footer`. Together with the 76px header, **220px of an 844px viewport (26%)** is chrome before scrolling — and the consent bar initially covers the bottom grid row and the footer links, which are also the smallest targets on the page.

## 9. What to copy, what to fix

**Copy:** `role="status" aria-live` filter announcements · `sr-only` numeric star ratings · skip link first in DOM · `aria-label` on icon-only controls · skeleton shaped like the real layout · reduced-motion branch · `:focus-visible` with `--color-focus-ring` on every `hui` control · decorative `alt=""` on pure-inspiration tiles.

**Fix first (ordered by cheapness × impact):**

1. Add `main`/`nav`/`footer` landmarks and a real `h1` to the home and products templates. *(hours)*
2. Give every legacy control the `:focus-visible` ring already used by `hui`; remove `outline:0` from the search input. *(hours)*
3. Make the card an `<a href>` (keep the JS enhancer) so photons are openable/linkable; keep the signup gate as an interstitial with a dismiss. *(days)*
4. Raise `--content-deemphasized` from `#a39e8f` to at least `#8a8578` (≈3.6:1) and stop using it for 12px text; darken control borders to ≥3:1 (`#cec7b5`). *(hours, token change)*
5. Bump touch targets: pills 34→40, footer links to 40 min-height with padding, drawer buttons 24→40. *(hours)*
6. Move the `#fff on #4dbc15` pair to `#222 on #4dbc15` (6.45:1) everywhere, or darken lime to `--palette-green-shade-2 #2b730d`. *(hours)*
7. Write a real no-results state with query echo, spelling suggestion and facet recovery. *(days)*
