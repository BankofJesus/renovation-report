# Houzz — Visual Language

What the surface *says*, decoded from 68 screenshots, the token layer, and the component CSS. Every rule below is tied to a mechanism that exists in production; anything reconstructed from impression alone is marked **INFER**.

---

## 1. The mood, stated plainly

**A quiet, warm, expensive photographic contact sheet.**

Houzz looks like a well-lit showroom binder, not like a SaaS dashboard and not like a social feed. The chrome is almost apologetic: a white 76px bar, a beige hairline, 32px of air, then wall-to-wall rooms. Everything that could be glossy was made matte; everything that could be grey was warmed to beige; everything that could be a card frame was reduced to a 4px image radius. The photography is the only saturated thing on the page and the layout exists to keep it that way.

Pixel evidence for the restraint: the top viewport of `/photos/…` at 1440 is **31.6% pure `#ffffff`** and the next-largest flat colour is `#2b2b2b` at 3.1%; only `#fbfbf9` (1.1%) registers as a tint. On the phone rendering it is **48.6% white**. The site is, measurably, mostly empty paper.

The one place the mood gets loud is the home hero — **7.2% pure black** — a dark editorial band selling Houzz Pro AI over a full-bleed photo, followed immediately by white again. Loud is a *section-level* event, never a page default.

### Adjective ladder (in order of evidence strength)

`warm · quiet · square · photographic · evenly-lit · matte · dense-but-breathing · faintly editorial · grown-up`

Not: playful, glassy, gradient-happy, neon, cartoonish, neumorphic, "AI purple".

---

## 2. Photo-first principles (the actual craft)

These are the mechanisms that make the grid look good. A clone must reproduce all eight.

1. **Square crop, always.** `aspect-ratio:1/1` on `.hui-photo-card__image-wrapper` with `object-fit:cover`. Source images are 2.09, 1.5, 0.83, 1.0 — the template flattens every ratio to 1:1. Uniform geometry is what makes an unordered photo set read as a composition.
2. **No frame.** No border, no white mat, no card background, no resting shadow. The image **is** the card. Radius 4px is the only chrome.
3. **Warm placeholder, never grey and never a spinner.** `background: var(--color-neutral-beige-300)` (`#f0eee8`) fills the tile before pixels arrive, so an unloaded grid still reads warm. Explicit skeleton blocks (`--chip`, `--facet`, `--all-filters`) mirror real component dimensions.
4. **Scrim before text.** White title and white CTA only appear over a `linear-gradient(0deg,rgba(0,0,0,.4) 0,transparent 50%,rgba(0,0,0,.4))`. Both top and bottom are darkened because the title sits top-left and the CTA centre — the gradient is shaped to the content, not generic 50% black.
5. **Hover reveals, never shouts.** Overlay goes `opacity:0 → 1` in 200ms. At rest the grid is 100% photography; the entire interaction layer is invisible until you point at it.
6. **One CTA, one icon, 40px.** The hover affordance is a single white-on-black "Save" chip with a heart. No share/zoom/edit stack, no dots menu. `share` exists only as a secondary chip.
7. **Responsive doses down, not up.** On phones the overlay is removed outright (`display:none <640px`) and replaced by a 36px circular save chip — the photo gets the full tile because hover is gone.
8. **Grid density is high and uniform.** 325px tiles, 32px gutters at 1440; 175px tiles, 8px gutters at 390. There are no hero-sized "featured" tiles inside the grid — no editorial hierarchy, just even rhythm. (Featured/carousel content lives in separate components.)

**INFER:** the even-density grid with no featured slot is deliberate — it makes the corpus feel bottomless and lets a user scan by thumbnail subject rather than by editorial ranking.

---

## 3. Material rules

| Material | Rule | Mechanism |
|---|---|---|
| Radius | 4px on images and buttons; `9999px` only for search, floating buttons, nav pills | `--radius-md` 44 refs |
| Elevation | flat at rest; `--shadow-raised` → `--shadow-md` on hover only | `.hui-photo-card__save-btn` |
| Shadow ink | beige-tinted `hsla(53,4%,43%,…)` / `hsla(45,9%,64%,…)`, never grey | `--shadow-*` definitions |
| Borders | one beige hairline `#dfdace`; black border only on hover/active | `.faceted-filters__pill:hover{border-color:#000}` |
| Dividers | `#e8e5dc` 1px, or a literal `\|` in the footer list | `.compact-footer__item+.compact-footer__item:before{content:"\|"}` |
| Scrims | 40% black gradient over photos; 50% black modal mask | photo overlay / `--color-overlay-dark` |

---

## 4. Colour behaviour

- The canvas is `#fff`; the neutral ladder is **warm** (`#fbfbf9 → #2b2b28`, the "beige" ramp). Even the greys are baked at hue 45-53.
- Ink is `#222`, never pure black for text; `#000` appears only in a handful of overlay/print rules.
- **Saturation is a signal with five reserved meanings:** teal `#007562` = brand/action history, lime `#4dbc15` = brand success/marketing, amber `#ffbe28` = stars and sale, red `#d73417` = danger/discount, blue+purple `#275ee7`/`#512bab` = Houzz Pro **AI only**.
- AI never borrows green. The `--content-ai` gradient is the only gradient used as a *brand* device.
- Sale pricing is the only place red gets to be decorative.

---

## 5. Typography behaviour

- Figtree at 16px/400 for body, 600 for every interactive label, 700 for headings. Humanist, low-contrast, slightly narrow — reads as editorial-neutral, not corporate.
- Line-height is pixel-locked to size (`16/24`, `24/28`, `32/36`) — tight enough to look set, loose enough not to jam.
- Display serif (BlackerPro) exists but is quarantined to CMS/Pro marketing.
- The **only tracked text** is the 12px bold uppercase footer bar (`letter-spacing:.5px`) — small caps are reserved for the legal strip and nothing else.
- Copy is sentence case and declarative: "Bathroom Ideas", "Save", "What are the bathroom renovation trends?", "Browse Professionals Near You". No exclamation marks, no "Oops!", no emoji.
- Numbers are load-bearing and set tabular: "1 – 20 of **1,471,686** photos".

---

## 6. Composition patterns to copy

1. **Even contact sheet** — uniform square tiles, 32px gutters, no featured slot (§2.8).
2. **Breadcrumb → 32px H1 → result count → facet row → grid** as the browse skeleton. The count under the H1 does the work of "there is a lot here".
3. **Full-bleed dark hero followed by white** on marketing pages — one loud band, then silence.
4. **Two-column hero** (copy 556px + form) capped at 1264px with 32px inner padding.
5. **`navbar → sheet → counter` for filters** with `role=status aria-live` announcements instead of a modal.
6. **Fixed 60px legal bar** with `|`-separated 12px caps, opening its dropdowns upward.
7. **Skeleton that mirrors the real layout** (109×32 "All Filters", 96×34 facet, full-radius chip) — loading looks like the page arriving, not like a spinner.

---

## 7. Forbidden patterns (do not do these on a Houzz clone)

| Forbidden | Because |
|---|---|
| Rounded-photo cards (12-20px) or circular image crops | The house radius is 4px; the tile corner is square |
| Any shadow on a resting card | Elevation is reserved for hover and floating chips |
| Cool grey backgrounds (`#f5f5f5`, slate) | The neutral ramp is warm beige; cool grey makes the photography look dingy |
| Gradient buttons, glassmorphism, blurred "frosted" panels | Flat fills only |
| Purple for things that are not AI | Purple/blue = Houzz Pro AI, exclusively |
| Neon or highlighter green as a large surface | Lime is an accent; `#fff` on lime is 2.46:1 |
| Full sentence-length card captions inside the grid | Titles are one line, ellipsised, top-left, hovering only |
| Featured/asymmetric tile inside the browse grid | Breaks the even contact-sheet rhythm |
| Underlined inline links in body copy at rest | Links underline on hover only (except the footer) |
| Icon-only action clusters on cards | Exactly one primary action, one optional secondary |
| Hero-sized type inside the grid | Grid type is 16px; 32px+ belongs to page-level H1/hero only |
| Banded alternating section backgrounds | One continuous white sheet |
| Motion on entrance (fade-in-up per tile) | Only overlay opacity; the grid is static |
| Emoji in UI copy, exclamation marks | Declarative, adult tone |
| Card frames with borders | Image *is* the card |
| Alternating text alignment | Left-aligned, always |

---

## 8. The tensions (what to imitate vs. what to fix)

The language is genuinely well-composed and simultaneously unfinished. The honest read:

| Strength worth cloning | Weakness not worth cloning |
|---|---|
| Photo-first composition with near-zero chrome | Three palettes live at once (teal / lime / black accent) so the "brand colour" is ambiguous |
| Warm beige neutrals instead of grey | De-emphasised text `#a39e8f` at 2.68:1 is too light |
| Shadow rationing | Legacy 3px/6px radii and 5/10/25px spacings contradict the 4px grid |
| Skeleton shaped like the real layout | Fixed 1030px home floor; dual layout by UA |
| One CTA per card | Card is not a link; click runs into a signup wall |

**One-line brief for a clone:** *warm white paper, square cropped rooms, 4px corners, hover-only chrome, beige hatlines, black type, teal for the old brand warmth and lime reserved for marketing — and never let the interface out-shout a photograph.*
