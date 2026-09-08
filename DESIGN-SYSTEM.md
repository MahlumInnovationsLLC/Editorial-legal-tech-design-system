# Editorial Legal-Tech Design System
### Structure, tokens, components and motion derived from legora.com (measured Sept 2026)

This document is written to be dropped into Claude Design (or any agent) as the governing design system. It describes *how the site is built*, not Legora's brand assets. Wordmark, copy, photography, video and the licensed typefaces are deliberately not included; the type stack maps to open fonts with matching metrics, and the accent colors are meant to be swapped per client.

Companion files: `tokens.css` (every value below as CSS custom properties), `system-sheet.html` (visual style sheet), `reference-screenshots/` (17 annotated captures of the live site, for your eyes only, not for reuse).

---

## 1. Design intent in one paragraph

A quiet, editorial, premium feel: paper-white backgrounds with a warm cast, a single deep forest-green accent used almost only on the primary button, tight negative-tracked grotesque headlines at large sizes, generous vertical whitespace, and full-bleed cinematic media (video) as the emotional carrier. Nothing shouts. Motion is restrained: soft opacity reveals, one pinned scroll-driven section as the centrepiece, and smooth (Lenis) scrolling. The layout is a 12-column fluid grid capped at 1680px with a tiny 24px gutter, so content runs almost edge-to-edge on large screens.

---

## 2. Foundations

### 2.1 Fluid root size (the most important trick)
`html { font-size: clamp(13.714px, 9.9965px + 0.347vw, 16px) }`
Every size on the site is in `rem`, so the whole page scales gently with the viewport instead of snapping at breakpoints. At 1440px the root is ~15.25px; headlines that are "3.75rem" render at 57px.

### 2.2 Breakpoints
| Name | Range | Notes |
|---|---|---|
| Desktop | ≥ 1200px | full nav, 4-up card grids |
| Laptop | 1025–1199px | same layout, tighter |
| Tablet | 747–1024px | 2-up grids, hamburger nav |
| Phone | ≤ 746px | 1-up, gutter 16px, headline steps down one size |

### 2.3 Color
Neutrals are warm (paper `#fafaf9`, sand `#ecece7`, muted text `#68655e`), never pure grey. The brand green appears on: primary button, CTA card background, footer wordmark end-state, and nothing else. The dark security band is `#1c221c` (near-black with a green cast), not `#000`. Editorial accents (orange `#e68846`, mocha `#967868`, sky `#bdd4f0`, slate `#98a7aa`, gold `#e1d5b6`, lime `#d0f289`) exist for illustrations, tags and one-off highlights, at most one per section.

Full palette lives in `tokens.css`.

### 2.4 Typography
| Role | Original face | Open substitute | Size / leading / tracking |
|---|---|---|---|
| Display h1 | Aktiv Grotesk VF 400 | Schibsted Grotesk 400 | 3.75rem / 105% / −.04em (phone 3rem) |
| Section h2 | Aktiv Grotesk 400 | Schibsted Grotesk 400 | 2.75rem / 105% / −.03em (phone 2rem) |
| h3 | Aktiv Grotesk 400 | Schibsted Grotesk 400 | 2.25rem / 120% / −.02em (phone 1.75rem) |
| h4 / lead paragraph | Aktiv Grotesk 400 | Schibsted Grotesk 400 | 1.5rem / 120% / −.01em |
| Body | Aktiv Grotesk 400 | Schibsted Grotesk 400 | 1rem / 140% / 0, color `#68655e` |
| Small (nav, buttons, labels) | Aktiv Grotesk 400 | Schibsted Grotesk 400 | .88rem / 140% |
| Caption / eyebrow | Aktiv Grotesk 400 | Schibsted Grotesk 400 | 12px, muted, sentence case (not uppercase) |
| Big numerals | Rhymes Display Thin/Light 300 | Schibsted Grotesk 300 or Instrument Serif | 6rem / 100% / −.03em |
| Editorial italic | Domaine Display Narrow Italic | Instrument Serif italic | used for pull-quotes / key words |
| Data / mono | Geist Mono, Fragment Mono | Geist Mono (Google) | 12–13px |
| Quote mark | Playfair Display italic | Playfair Display italic | oversized `"` above testimonials |

Rules: headings are *regular weight*, never bold; hierarchy comes from size and tracking. Only one weight (500) appears anywhere, on the nav wordmark. Body copy is muted grey, headings are ink. Eyebrows are 12px sentence-case, not uppercase tracking-wide labels.

### 2.5 Spacing
Base steps: 5, 10, 15, 24, 30, 60, 90, 120. Cards pad 30px. Section inner padding `30px 24px`. Column gap 15px, block gap 30 or 60px. Sections are separated by large empty air (120–200px) rather than by background changes; when a background does change (sand band, dark band) it is full-bleed.

### 2.6 Radii
Pill `99px` for every button, chip and progress indicator. Panels (dropdown, CTA card) `15–16px`. Image cards `5px` or `2px` (photos in grids are nearly square-cornered). One oversized `32px` for large feature cards.

### 2.7 Borders and shadows
No drop shadows anywhere. Structure comes from hairlines: `1px #e6e6e6` on light, `1px rgba(255,255,255,.12)` on dark. Cards on the dark band are hairline-bordered cells that share edges (a table, not floating cards).

---

## 3. Layout system

### 3.1 Container
`width: min(100vw − 48px, 1680px)`, centered. Gutter drops to 16px under 1024px. Content therefore touches almost the edges on a 1440 display (24px in), which is a signature of the look.

### 3.2 Grid
12 columns, 15px gap. Common splits:
- **Two-column editorial**: 6 / 6 with text on the left and a 2-up paragraph pair on the right (Vision section), or a left statement column and a right stat list (ROI section).
- **4-up card row**: `repeat(4, minmax(0,1fr))`, gap 30px, each card = image (4:5) + title (h4 1.5rem) + body.
- **5-up hairline table**: security band, `repeat(5, 1fr)` with shared 1px borders.
- **Asymmetric hero card**: CTA card is 62% text / 38% image, 16px radius, on brand-deepest green.

### 3.3 Section anatomy (home page, in order)
1. **Hero** — 100svh, full-bleed autoplay muted looping video, 25% ink scrim, headline anchored bottom-centre (`3.75rem`, white), sub-line + primary pill button in a row underneath. Words fade in one by one.
2. **Logo bar** — 83px tall, "Trusted by" caption left, 8 monochrome logos evenly spaced, no borders.
3. **Section intro** — centered h2 + one-line muted sub, 200px of air above.
4. **Pinned feature (the showpiece)** — a 300vh-tall track; inside it a `position: sticky; top: 0; height: 100vh` stage with a dark video/render background. Left column holds a vertical accordion of 7 pills (glass: `rgba(255,255,255,.25)` on dark, pill radius, 13.4px labels, "+" icon dot). As the user scrolls, each pill expands in turn into a rounded card revealing a paragraph; a thin segmented progress pill sits `sticky; bottom: 30px` at bottom-left. Exit line: muted statement left, secondary pill link right.
5. **Card row** — h2 left with a 4-line paragraph under it, then 4-up image cards.
6. **Carousel** — centered h2 + sub, prev/next round buttons at the far edges, a segmented pill progress indicator centered, then a center-mode carousel where the active slide is larger (portrait 1.4×) and neighbours are square; each slide shows a label pill at top.
7. **Full-bleed video band** — 100vh street video, then a two-column ROI block: left a lead paragraph (1.5rem), right a stacked list of three stats (6rem light numerals, hairline above each, caption at right).
8. **Vision band** — sand background `#ecece7`, h2 left, two paragraph columns right, then a small portrait card bottom-left (name + role caption) and a large photo bottom-right.
9. **Dark band** — `#1c221c`, white h3 with a `↳ Read more` link in the same size but 50% white, small caption paragraph, then the 5-cell hairline certification table with outline badge icons bottom-left in each cell.
10. **CTA card** — centered card, brand-deepest green, 16px radius, h3 white left + small paragraph + light-grey pill button at the bottom, illustration on the right.
11. **Footer** — four link columns (12px headers muted, 14px links ink), a giant wordmark centered (sage `#a1c699` that fills to forest green on scroll), then a legal row: policies left, secondary links centre, socials right, © right-aligned.

### 3.4 Navigation
- Fixed, 72px tall, transparent over the hero, then a solid `#fafaf9` bar once scrolled (variant switch, not a blur).
- Three zones: links left (13.4px, gap ~30px), wordmark dead centre (medium weight, 1.2rem-ish, letter-spaced serif-style wordmark), right zone `Log in` text + primary pill.
- Over the hero all text is white; over content it is ink. Nav variants in source: `Transparent`, `White`, `Dark`.
- Hovering a nav item gives it a light pill highlight (`#fafaf9`, 15×9 padding) and opens a **frosted dropdown**: `rgba(0,0,0,.4)` + `backdrop-filter: blur(20px)`, 15px radius, two columns of 12px links, a hairline divider, then a "New products" caption group. Panel is anchored under the item, not full-width.
- Tablet/phone: hamburger; menu is a full-height overlay using the same frosted panel.

---

## 4. Components

### 4.1 Buttons (all 30px tall, pill)
| Variant | Background | Text | Notes |
|---|---|---|---|
| Primary | `#005032` | white | `padding: 5px 5px 5px 15px`, trailing 20px white circle with a 10px arrow icon |
| Secondary | `#e6e6e6` | ink | same anatomy, arrow circle is ink on light |
| On-dark | `#e6e6e6` | ink | used inside the green CTA card |
| Ghost / text | transparent | inherits | `Log in`, `padding: 10px 15px` |
| Glass pill | `rgba(255,255,255,.25)` | white | chips on video/dark stages |

Hover: the button *widens* (`transition: width .5s cubic-bezier(.625,.05,0,1)`) rather than changing color; arrow circle nudges right. Label 13.4px (.88rem), regular weight.

### 4.2 Chips / accordion pills
Glass pill, 13.4px label, 20px "+" dot on the right, `padding: 10px 15px`. Active state expands to a 15px-radius card, label becomes an eyebrow, body paragraph 1rem white appears below.

### 4.3 Cards
- **Image card**: image 4:5 with `5px` radius, 30px gap, h4 title, body muted. No border, no shadow.
- **Hairline cell**: 30px padding, 1px border shared with neighbours, title small, body 13px, outline badge 48px at the bottom.
- **Stat row**: hairline top, 6rem numeral left, caption right-aligned column; numerals count up on reveal.
- **Testimonial card**: image 4:5 with a small uppercase-ish tag pill overlaid top-left, oversized serif quote mark, quote in 1.5rem ink, name small ink, role small muted.
- **Portrait card**: 270px photo, name small ink, role small muted, left-aligned.

### 4.4 Progress indicators
Segmented pill: 6 dots + one elongated dash, 8px tall, in a `rgba(255,255,255,.25)` or `#e6e6e6` track; active segment is ink/white.

### 4.5 Icons
Thin 1px outline, 16–24px grid. Arrow-right inside a filled circle for buttons; `↳` glyph for inline "Read more" links; "+" for expandable pills; circular outline badges for certifications.

### 4.6 Media
Video: `object-fit: cover`, autoplay, muted, loop, playsinline, with a poster. Always with a 25% ink scrim when text sits on it. Photos: warm, low-saturation architecture and interiors; portraits on neutral backgrounds.

---

## 5. Motion

### 5.1 Reveal (Framer "appear")
Elements start at `opacity: 0.001` (never `0`, so layout is measured) and tween to 1. No translate, no scale. Timing:
- Hero elements: `0.6s`, delay `0.2s`, linear.
- Everything else: `0.4–0.5s`, ease `cubic-bezier(.12,.23,.5,1)`, staggered delays `0.25 / 0.3 / 0.4 / 0.5s` across sibling groups.
- Triggered once, when the element enters the viewport.

### 5.2 Hero headline
Words are individual spans that fade in sequentially (≈120ms apart) using the hero timing above.

### 5.3 Pinned scroll section
`height: 300vh` track → inner `sticky; top: 0; height: 100vh`. Scroll progress (0–1) drives which accordion pill is expanded and the width of the progress segment. Expansion uses `.5s cubic-bezier(.625,.05,0,1)`.

### 5.4 Hover
Opacity `.3s ease-out` for links and logos; width expansion for buttons; nav item background fade.

### 5.5 Smooth scrolling
Lenis smooth scroll on `html.lenis` (`scroll-behavior: auto` under it, `[data-lenis-prevent]` for inner scrollers). Duration ≈1.2s, ease-out exponential. Respect `prefers-reduced-motion`.

### 5.6 Scroll-linked color
Footer wordmark interpolates from sage `#a1c699` to forest `#00301e` as it enters the viewport.

### 5.7 Counters
Stat numerals count from 0 to value over ~1.2s on reveal, keeping the unit suffix static.

### 5.8 Carousel
Center-mode, CSS keyframe-driven progress bar per slide, prev/next buttons, active slide scales up (portrait) with a `0.5s` expand ease.

---

## 6. Page templates (how to compose new pages)

**Marketing home**: Hero → Logo bar → Intro → Pinned feature → 4-up cards → Carousel → Video band + stats → Sand band (two-column) → Dark band (hairline table) → CTA card → Footer.

**Product page**: Nav → Left-aligned h1 in 200px of air → 4-up or 2-up cards → alternating text/media 6/6 rows → CTA card → Footer.

**Listing page (customers, blog)**: Left-aligned h1 → one featured dark card (6 cols) beside two testimonial cards (3 + 3) → grid continues 3-up → Footer.

**Rules of composition**
1. One h2 per section, left-aligned by default; centre only for intro and carousel sections.
2. Paragraphs never exceed ~55 characters per line on desktop (4-line paragraphs under a headline are the norm).
3. Only one primary button visible per viewport.
4. Backgrounds change at most twice per page (one sand band, one dark band).
5. Let media go full-bleed; let text sit inside the container.

---

## 7. Swapping in a brand
Change `--color-brand*`, `--font-sans`, `--font-display`, and the wordmark. Keep the neutrals, the fluid root, the radii and the motion; those are what make it feel like this system.
