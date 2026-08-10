# ClosetAI — Design Specification

AI closet manager & outfit recommender. This document specifies the visual system used in `ClosetAI Landing.dc.html` (marketing landing page + in-app screen mockups).

---

## 1. Brand

| Item | Value |
|---|---|
| Product name | **ClosetAI** (one word, capital C and AI) |
| Positioning line | "Everything you own. One perfect outfit every morning." |
| Voice | Confident, dry, concrete. Numbers over adjectives. Never "revolutionary", never emoji. |
| Logo mark | 26×26px rounded square (`border-radius: 8px`) in Blueberry `#3F4FE3`, containing a 10×10px Lime `#D9F24E` square with `border-radius: 3px`. Reads as a folded garment in a drawer. |
| Wordmark | "ClosetAI" set in Tekton (novelty/architect hand), 26px in nav, 24px in footer. |

---

## 2. Typography

### Families

| Role | Stack | Notes |
|---|---|---|
| Display / novelty | `'Tekton Pro', 'Architects Daughter', cursive` | Wordmark, one accent phrase per section, step numerals, the in-app question headline. Architects Daughter (Google Fonts) is the web fallback when Tekton isn't installed locally. |
| Primary block | `Archivo, Helvetica, sans-serif` | All headings, body, UI. Weights 400 / 500 / 600 / 700 / 800. |
| Mono / label | `'Archivo Narrow', monospace` | Uppercase micro-labels, image placeholder captions, screen captions. |

Fonts loaded via Google Fonts: `Architects+Daughter`, `Archivo:wght@400;500;600;700;800`, `Archivo+Narrow:wght@500;600`.

### Type scale (landing page, desktop)

| Token | Size / weight / tracking | Line height | Use |
|---|---|---|---|
| Display XL | 70px / 800 / −0.035em | 0.98 | H1 hero |
| Display XL — accent | 76px / 400 Tekton | 0.98 | Hero's third line, Blueberry |
| H2 | 46px / 800 / −0.03em | 1.05 | Section headings ("A stylist that has actually seen your closet") |
| H2 — dark section | 44px / 800 / −0.03em | 1.05 | "Inside the app" |
| H2 — CTA | 50px / 800 / −0.035em | 1.02 | Final CTA block |
| H3 | 22px / 700 / −0.02em | ~1.25 | Feature card titles |
| H3 small | 19px / 700 | ~1.3 | How-it-works step titles |
| Price | 52px / 800 / −0.04em | 1 | Pricing figures |
| Lead paragraph | 18px / 400 | 1.55 | Hero subhead |
| Body | 16px–16.5px / 400 | 1.55 | Section intros, CTA copy |
| Body small | 14.5px / 400 | 1.6 | Card body copy, list items |
| Meta | 13px–13.5px / 400–500 | 1.4 | Nav links, footer, social proof |
| Eyebrow | 12px / 700 / 0.08–0.16em / uppercase | 1 | Section eyebrows, badges, pricing tier names |
| Ticker | 13px / 600 / 0.14em / uppercase | 1 | Dark stat strip |
| Mono label | 11–11.5px / 600 / 0.1–0.12em / uppercase | 1 | Card footers, screen captions |

### Type scale (in-app screens, 274px-wide screen)

| Element | Size / weight |
|---|---|
| Screen title ("My closet", "Today's fit", "This week") | 22–27px / 800 / −0.02em |
| Section question (Tekton) | 30px / 400, line-height 1.12 |
| Card title | 13–13.5px / 700 |
| Body / reasoning | 13px / 400, line-height 1.5–1.55 |
| Row subtitle | 12px / 400, 55% ink |
| Chips & pills | 10.5–11.5px / 600–700 |
| Micro-label (uppercase) | 10–11px / 700, 0.08–0.12em |
| Button label | 13–13.5px / 600–700 |

**Rules:** never below 10px in app mockups; body copy carries `text-wrap: pretty`, the H1 carries `text-wrap: balance`. Maximum one Tekton element per viewport region — it's punctuation, not a body face.

---

## 3. Colour

### Core palette

| Token | Hex | Role |
|---|---|---|
| **Blueberry** | `#3F4FE3` | Primary action, logo, feature card 1, "Ask" screen background, links, step 01 |
| **Lime** | `#D9F24E` | Highlight / positive. Hero badge, feature card 2, match pill, pricing Plus card, in-app primary confirm |
| **Tomato** | `#F2542D` | Energy / final CTA background, favourite button, step 02, insight accents |
| **Ink** | `#14151A` | Text, dark sections, secondary buttons |
| **Ink 2** | `#26282F` | Phone bezel |
| **Paper** | `#F7F5EF` | Page background, in-app screen background (warm off-white, very low chroma) |
| **Card white** | `#FFFFFF` | Cards on Paper |
| Blueberry hover | `#2E3CC4` | Primary button hover |

### Alpha ramp (derived, never new hues)

| Purpose | Value |
|---|---|
| Body text on Paper | `#14151A` |
| Secondary text | `rgba(20,21,26,.62)` |
| Tertiary / meta | `rgba(20,21,26,.55)` |
| Muted label | `rgba(20,21,26,.45)` |
| Hairline border | `rgba(20,21,26,.08)` |
| Card border | `rgba(20,21,26,.10)` |
| Chip border | `rgba(20,21,26,.14–.18)` |
| Text on Ink | `#F7F5EF`, muted `rgba(247,245,239,.55–.6)` |
| Surface on colour | `rgba(255,255,255,.12–.18)` |

### Usage rules
- One saturated colour per surface. Never Blueberry text on Tomato, never Lime on white (Lime is a background only — it fails contrast as text).
- Ink text on Lime; white text on Blueberry and Tomato.
- Backgrounds across the page: Paper (default) → Ink (ticker, "Inside the app") → Tomato (CTA). Two dark/colour blocks maximum, spaced apart.
- Links: default Blueberry `#3F4FE3`, hover Tomato `#F2542D`.

---

## 4. Layout & spacing

### Grid
- Content max width **1200px**, horizontal padding **28px**, centered.
- Hero: 2 columns `1.05fr / .95fr`, gap **56px**.
- Feature cards & how-it-works: 3 equal columns, gaps **20px** and **28px**.
- Pricing: 2 equal columns, gap **20px**.
- App showcase: flex row, gap **26px**, wraps.

### Vertical rhythm (section padding, top/bottom)
| Section | Padding |
|---|---|
| Header | 14px vertical, sticky |
| Hero | 74 / 60 |
| Ticker | 18 / 18 |
| Features | 88 / 20 |
| How it works | 80 / 10 |
| Inside the app | 70 / 76 (inside a 40px-radius Ink block) |
| Pricing | 84 / 20 |
| CTA | 70 / 90 |
| Footer | 30 / 46 |

### Spacing steps
Use `4 · 6 · 8 · 10 · 12 · 14 · 16 · 20 · 22 · 26 · 32 · 40 · 56` px. Sibling groups are laid out with flex/grid + `gap`, never margins on children.

### Radii
| Element | Radius |
|---|---|
| Pills, buttons, chips | `999px` |
| Small tiles / rows in app | 11–16px |
| App cards | 20–22px |
| Landing cards | 26px |
| CTA block | 34px |
| Dark section top | `40px 40px 0 0` |
| Phone bezel / screen | 40px / 33px |
| Logo mark | 8px |

### Elevation
Deliberately flat. Only two shadows exist:
- Hero phone: `0 40px 70px -30px rgba(20,21,26,.5)`
- Everything else: 1px hairline borders instead of shadow.

---

## 5. Components

**Buttons**
- Primary: Blueberry bg, white, 15px/600, padding `15px 26px`, radius 999px, hover `#2E3CC4`.
- Dark: Ink bg, Paper text, padding `11px 20px` (nav) or `16px 26px` (CTA).
- Ghost: 1.5px border `rgba(20,21,26,.18)`, hover border Ink.
- In-app primary: full-width, radius 14–16px, padding 12–13px.

**Badge / pill** — Lime bg, 12px/700, 0.08em uppercase, padding `7px 14px`, radius 999px, optional 6px Ink dot.

**Card** — white, 1px `rgba(20,21,26,.10)` border, 26px radius, padding `30px 26px 26px`, min-height 300px, flex column with a mono label pushed to the bottom via `margin-top:auto`. Icon: 44×44px, radius 14px, tinted surface.

**Numbered step** — 2px Ink top border, 18px top padding, Tekton numeral 44px in a rotating accent (Blueberry → Tomato → Ink).

**Phone frame** — bezel `290×606px`, `box-sizing:border-box`, Ink 2 bg, 40px radius, 8px padding; screen exactly `274×590px`, `overflow:hidden`, 33px radius. Content must fit 590px — content never relies on the bezel to clip it. Hero phone is larger: `330×672`, 46px radius, 9px padding, screen 38px radius.

**Garment placeholder** — `repeating-linear-gradient(135deg, <tint> 0 6px, <tint-light> 6px 12px)` at 45°-diagonal, tinted with Blueberry / Tomato / Lime / Ink at 5–20% alpha. Optional caption in Archivo Narrow 10px uppercase. **These are placeholders for real garment photography** — swap the gradient for `background-image` at the same radius.

**Tab bar** — four 20×20px rounded squares (radius 6px), active Ink, inactive `rgba(20,21,26,.16)`, `justify-content: space-around`.

---

## 6. Motion

| Name | Definition | Applied to |
|---|---|---|
| `caiFloat` | translateY 0 → −10px → 0, 7s ease-in-out infinite | Hero phone |
| `caiFade` | opacity 0 + translateY 6px → settled | Outfit swap |
| Hover | colour/border change only, no transform | Buttons, nav |

Header: `position: sticky`, `rgba(247,245,239,.86)` + `backdrop-filter: blur(14px)`, 1px bottom hairline.

---

## 7. Interaction & state

- **Shuffle** — cycles a set of three outfits (name, match %, four garments, three reason tags). The reason tags are the product promise made visible; every recommendation ships with a *why*.
- **Tweakable props**: `outfitStyle` (Minimal / Bold / Street — swaps the demo outfit dataset), `autoShuffle` (boolean, 4.2s cycle), `showWeather` (boolean, toggles the weather/calendar pair).
- Touch targets in app mockups ≥44px effective height.

---

## 8. Page structure

1. **Sticky header** — mark + wordmark, 4 nav links, dark "Get the app" pill.
2. **Hero** — Lime eyebrow badge, 3-line H1 with Tekton accent, lead paragraph, dual CTA, avatar-stack social proof; live phone mockup with Lime and Tomato blur blobs behind.
3. **Ticker** — Ink strip, three uppercase claims, wraps at narrow widths.
4. **Features** — three cards: Blueberry (auto-tagging), Lime (daily styling), white (wardrobe insights).
5. **How it works** — three numbered steps under rules.
6. **Inside the app** — Ink block, three phones: Closet grid · Ask for a look · Plan & insights, each with a mono caption.
7. **Pricing** — Free (white) vs Plus $6/mo (Lime).
8. **CTA** — Tomato block, 50px headline, two store buttons.
9. **Footer** — Tekton wordmark, links, copyright.

---

## 9. Do / don't

**Do** — keep whitespace generous; let one colour own each surface; state numbers ("342 items", "$1.40 / wear"); use hairlines instead of shadows; keep Tekton to one element per region.

**Don't** — gradient backgrounds (beyond the placeholder hatching), emoji, drop shadows on cards, Lime as text, more than three accent colours in one viewport, hand-drawn illustration, body copy under 13px.
