# ClosetAI — Project Description

*An AI-powered Smart Wardrobe Assistant. This document captures the product thinking behind ClosetAI: the problem, the ideas considered and rejected, the chosen solution, the intended architecture, and the roadmap.*

> **Status: design phase. No application code has been written yet.**
>
> A team of two is currently designing the product. The only artifact that exists so far is [design.md](design.md) — the visual design specification. Everything in this document is intent, not implementation.
>
> When building starts, the application will be **coded entirely by coding agents** (Claude Code and similar), driven from these design documents. That shapes how this spec is written: it is meant to be precise enough to hand to an agent as a source of truth, rather than a set of notes for a human to fill in the gaps of.

---

## 1. The Problem

The project started from a real household problem: a family member owns hundreds of clothes, and the wardrobe is so overcrowded that she can't find things — not because they're lost, but because there are too many and the space is congested.

The underlying pain points:

- Can't remember what she owns
- Wastes time searching
- Buys duplicates of clothes she already has
- Doesn't know what matches with what
- Seasonal clothes get forgotten entirely

The real problem was identified as **organization + discovery**, not storage.

---

## 2. Ideas Explored

Ten directions were considered, from a plain digital inventory up to a full AI stylist:

| # | Idea | Verdict |
|---|------|---------|
| 1 | Digital wardrobe inventory (photo, name, category, color, brand, size, season) | Too common — many apps already do this |
| 2 | Outfit planner + calendar + "not worn in X months" | Good, kept as a later feature |
| 3 | **AI closet assistant — upload photo, AI auto-detects type/color/pattern** | **Chosen as the core** |
| 4 | QR codes on shelves for physical location | Rejected — clothes move around constantly |
| 5 | AI outfit generator based on weather/occasion | Kept as a later phase |
| 6 | Wardrobe heat map (most/least worn) | Kept for analytics phase |
| 7 | Laundry tracker (dirty → washing → drying → available) | Optional v2 |
| 8 | Packing assistant for trips | Optional v2 |
| 9 | Shopping assistant / duplicate alert | Kept as a feature |
| 10 | Family shared wardrobe | Optional v2 |

### Rejected onboarding shortcuts

The hardest design question was: *how do you get 200–300 clothes into the app without the user hating it?* These automation ideas were explicitly rejected:

- **Gmail / email order-history scraping** — most users won't grant Gmail permission
- **Receipt scanning** — users don't trust sharing receipts, and receipts are unreliable
- **Recording a video of the wardrobe** — inaccurate unless every item is individually shown
- **Manual typing** — nobody has the patience
- **Photographing all 300 items individually** — too slow, and fills up phone storage
- **"Only add new clothes, skip old ones"** — unacceptable; the user must be able to add both old and new

---

## 3. The Chosen Solution

> **AI Bulk Wardrobe Setup + Incremental Updates**

### Onboarding (one time, ~30–45 minutes)

1. Empty the wardrobe
2. Spread 15–20 clothes on a bed, without heavy overlap
3. Take **one photo**
4. AI detects each item, draws a bounding box, and crops each one into a separate entry
5. AI classifies each crop: type, color, pattern, sleeve length, season
6. User reviews a checklist screen and fixes anything wrong before saving
7. Repeat until the wardrobe is done

300 clothes ≈ **15–20 photos** instead of 300.

### Everyday use

- Buy something new → one photo → AI adds it
- Donate or discard → delete from the app

### Two supported workflows

- **Bulk upload** — new users building their wardrobe fast
- **Single upload** — existing users adding one new item

Nobody is forced into one method. Images are compressed and stored in the cloud, so the app never eats phone storage.

### Why this won

No typing, no Gmail access, no receipt scanning, no QR codes, no special hardware, no 300 individual photos — and it's actually achievable with today's vision models. Fully automatic capture would be unreliable and frustrating; a one-time AI-assisted bulk scan is a fair trade for a user who already loses time every week searching.

---

## 4. Feature Set

*[flows.md](flows.md) is the authority on how these appear as screens and how they behave when empty, loading, failing, or awaiting confirmation. The list below is scope; the flows document is behaviour.*

**Authentication** — login, signup, JWT, forgot password

**Dashboard** — total clothes, per-category counts, recently added, most-used colors, suggestions

**AI Bulk Scan** ⭐ — one image → many items detected, cropped, classified, reviewed, saved

**Single Scan** — one image → category, color, pattern, season → save

**Wardrobe** — card grid with filters for category, color, season, brand, plus search

**AI Natural-Language Search** — "show me black shirts", "show clothes for winter"

**Outfit Recommendation** — pick an occasion (Interview, College, Gym, Wedding, Party) and get an outfit

**Forgotten Clothes** — "not worn in 287 days — try wearing this today"

**Duplicate Detection** — "you already own 3 white shirts, still add?"

**Profile** — statistics, favorite colors, most-used category, export wardrobe, delete account

**Optional v2** — barcode scanning, voice search, weather integration, packing assistant, outfit sharing, calendar planner, laundry tracking, AI stylist chatbot

---

## 5. Tech Stack (planned)

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript, Vite, Tailwind CSS, React Router, Axios, Framer Motion, react-icons, react-hot-toast, react-dropzone |
| Backend | Spring Boot, Spring Security, JWT, Hibernate, Maven |
| Database | PostgreSQL |
| Image storage | Cloudinary |
| AI service | Python + FastAPI, YOLO (detection), CLIP (classification), optionally an LLM vision API |
| Deployment | Vercel (frontend), Railway (backend), Render (AI service), Neon PostgreSQL |

Spring Boot was chosen over Node for the backend specifically to strengthen a Java/SDE résumé.

---

## 6. System Architecture

```
                React Frontend
                     │
              Spring Boot API
                     │
      -------------------------------
      │              │              │
 PostgreSQL      Cloudinary      Python AI Service
                                   │
                          YOLO Detection
                                   │
                           Clothing Metadata
```

### Integration decisions (settled)

**Transport: REST, everywhere.**

```
React  ──REST──►  Spring Boot  ──REST──►  Python AI service
```

Plain JSON over HTTP for both hops. No GraphQL, no gRPC, no message queue. Nothing about this product's traffic justifies the extra machinery, and REST keeps every boundary inspectable with `curl` — which matters when coding agents are writing both sides of it.

Implications to carry into the contract:

- The frontend never calls the AI service directly. Spring Boot owns auth, storage, and persistence, and is the only client of the AI service.
- Image bytes cross the boundary once. The backend uploads to Cloudinary and hands the AI service a URL, rather than proxying the file twice.
- Bulk detection is potentially slow, so the scan endpoint should return a job id and be polled, rather than holding a request open. This also matches the flows, where detection queues and the user keeps shooting.

**AI: pre-trained models, not trained from scratch.**

- **YOLO** for detecting and locating individual garments within one photo — this is the bulk-scan feature.
- **CLIP** (or an equivalent vision model) for classifying each crop: category, colour, pattern, fabric, fit, season.
- No custom model training. Fine-tuning stays out of scope until the pre-trained baseline is measured and found wanting.

### Data model

**User** — id, name, email, password, createdAt

**Clothing** — id, userId, imageUrl, category, color, pattern, season, brand, material, timesWorn, lastWorn, createdAt

**Outfit** — id, userId, name

**OutfitItems** — id, outfitId, clothingId

### Planned repository layout

```
ClosetAI/
├── frontend/
├── backend/
├── ai-service/
├── docs/
├── design.md
├── flows.md
├── description.md
└── README.md
```

### Planned frontend structure

```
frontend/src/
├── assets/
├── components/
│   ├── common/      (Button, Container, Logo, SectionTitle, Card)
│   ├── layout/      (Header, Footer, AppShell, TabBar)
│   ├── landing/     (Hero, Ticker, Features, HowItWorks, AppShowcase,
│                     Pricing, CTA)
│   ├── upload/      (UploadBox, ImagePreview, AnalyzeButton, ReviewList)
│   └── wardrobe/    (GarmentCard, FilterBar)
├── pages/           (Landing, Login, Register, Dashboard, Wardrobe,
│                     SingleUpload, BulkUpload, Search, Profile,
│                     Settings, NotFound)
├── services/        (api clients)
├── hooks/
├── context/
├── types/
├── utils/
├── routes/
└── styles/
```

### Design language

The visual system is specified in full in [design.md](design.md) and is the authority for anything visual. In short:

- **Palette** — Blueberry `#3F4FE3` (primary), Lime `#D9F24E` (highlight, background only), Tomato `#F2542D` (energy/CTA), Ink `#14151A` (text and dark sections), Paper `#F7F5EF` (page background). One saturated colour per surface.
- **Type** — Archivo for everything structural, Archivo Narrow for uppercase micro-labels, Tekton / Architects Daughter as a novelty accent limited to one element per region.
- **Feel** — deliberately flat: hairline borders instead of shadows, generous whitespace, concrete numbers over adjectives, no emoji and no gradients.

Note that this replaces an earlier dark slate/indigo exploration; that direction is dead and should not be resurrected.

---

## 7. Roadmap

### Phase 0 — Design (current)

- [x] Problem definition and solution selection
- [x] Visual design specification — [design.md](design.md)
- [x] Product description — this file
- [x] Screen-by-screen flows and states — [flows.md](flows.md)
- [x] API style — REST between all three tiers (see §6)
- [x] AI approach — pre-trained YOLO + CLIP, no custom training (see §6)
- [ ] API contract — the actual endpoints, payloads, and error shapes
- [ ] Data model finalized (must cover the fields `flows.md` assumes — see §8)

Nothing gets implemented until the design documents are settled. The point of the design phase is that the agents doing the build should never have to guess.

### Build phases

| Phase | Scope |
|---|---|
| 1 | Project setup — repo, folder structure, tooling, CI |
| 2 | Frontend UI — Vite + React + TS + Tailwind, pages, components, routing, built to `design.md` |
| 3 | Wardrobe CRUD against mocked data — delete, edit, favorite, details, search, filters |
| 4 | Authentication — Spring Boot + Spring Security + JWT |
| 5 | Database — PostgreSQL schema and persistence |
| 6 | Image upload — Cloudinary, store URLs in Postgres |
| 7 | AI single detection — auto-fill category/color/pattern/sleeves |
| 8 | AI bulk detection — YOLO bounding boxes → crop → review → save |
| 9 | AI search, outfit recommendation, analytics |
| 10 | Deployment |

**Guiding principle:** don't start with AI. Build a solid full-stack app with auth, uploads, and wardrobe management first, then layer intelligence on top — so there is always a working application, built in small milestones with real Git history.

---

## 8. Current Status & How the Build Will Run

### Where things stand

Nothing has been built. There is no `frontend/`, no `backend/`, no `ai-service/`, no repository scaffolding. The project consists of three documents:

| File | Purpose |
|---|---|
| `design.md` | Visual design specification — brand, type, colour, layout, components, motion, page structure |
| `flows.md` | Screen-by-screen flows and their empty / loading / error / review states |
| `description.md` | This file — problem, solution, features, architecture, roadmap |

An earlier exploratory session produced a throwaway React prototype (dark slate/indigo, mocked analysis, Local Storage persistence). It is **not** part of this project and is superseded by `design.md`. Treat this repo as a clean slate.

### Who is doing what

- **Design** — a team of two, working on the documents above. Product decisions, visual system, flows, and contracts are settled here first.
- **Implementation** — done entirely by coding agents (Claude Code and equivalents). No hand-written application code is planned.

### What that implies

Because the build is agent-driven rather than hand-written, the design phase carries more weight than it normally would:

1. **The documents are the source of truth.** An agent will follow whatever is written. Anything left vague gets invented, and invented decisions are how a codebase drifts away from its design.
2. **Specify states, not just happy paths.** Every screen needs empty, loading, error, and — for bulk scan — the review/correction state defined before it is built.
3. **Pin the contracts.** API shapes, the clothing data model, and the AI service's response format should be written down before phase 4, so frontend and backend can be built against the same spec.
4. **Build in vertical slices.** One feature at a time, end to end, verified before the next. That keeps agent output reviewable and keeps a working app at every point.
5. **Design tokens over ad-hoc values.** The palette, spacing steps, and radii in `design.md` should land as actual tokens in the codebase, so an agent has no reason to guess a hex value.

### Open items to reconcile

`flows.md` moved the product forward in ways this document hasn't caught up with yet. These need a decision before the API contract is written:

- **Shape of the app.** `flows.md` describes a camera-first mobile app with a four-tab bar (Today · Closet · Ask · Insights) and Today's fit as the launch screen. §4 here still lists a web dashboard with its own login and register pages. Pick one — the flows are more specific and probably right, in which case the page list in §6 needs rewriting.
- **Auth is absent from the flows.** Onboarding goes straight to permissions. Decide whether there is an account at all in v1, or whether the closet is local-first with sync added later. This decides whether phase 4 exists.
- **New concepts introduced by the flows** that the data model must now cover: wash status, cost-per-wear (so: purchase price), wear log with timestamps, taste training from swipes and rejections, calendar-derived occasions, locked outfits per day, and a shopping-gap list with persistent dismissals.
- **Confidence handling.** The flows deliberately replace a confidence percentage with a targeted question about the uncertain field. The AI service's response format must therefore return per-field confidence, not one score per garment.
- **Offline behaviour is a real requirement**, not a nicety — captures queue locally, Today's fit reads from cache, and pending items surface in the grid. That constrains the storage design well before the backend exists.

### Immediate next steps

1. Resolve the open items above
2. Write the actual REST contract — endpoints, request/response payloads, and error shapes for both hops — including the per-field confidence shape and the async scan job
3. Finalize the clothing data model against everything `flows.md` assumes
4. Only then: hand phase 1 to a coding agent

---

## 9. Positioning

Résumé framing:

> Developed an AI-powered Smart Wardrobe Management System that automatically detects clothing items from bulk images using computer vision, organizes a digital wardrobe, and provides AI-powered outfit recommendations and natural language search.

The goal is a project that reads as a polished SaaS product rather than another CRUD app — combining computer vision, cloud storage, full-stack development, authentication, database design, and a genuine everyday problem.
