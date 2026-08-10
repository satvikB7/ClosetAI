# ClosetAI — Flows & States

Companion to [design.md](design.md). Every screen, the path through it, and what it looks like when there's nothing, something loading, something broken, or something to confirm.

Four state names used throughout:
- **Empty** — no data yet, and that's expected.
- **Loading** — work in progress; show the shape of the answer, never a spinner alone.
- **Error** — the work failed or the input was unusable; always name the fix.
- **Review** — the AI produced something the user must accept, correct, or reject before it becomes truth.

Governing rule: **the AI never writes to the closet without a Review state.** Recognition is a proposal, not a fact.

---

## 0. Flow map

```
Install
  └─ Onboarding (3 cards) ─────────────┐
                                       ▼
                              Scan closet ──► Review detected items ──► Closet grid
                                       │                                    │
                                 Teach taste (swipe 12)                     │
                                       ▼                                    ▼
                                 Today's fit ◄──── Ask for a look ────► Item detail
                                       │                                    │
                                       ├─ Wear this ──► Worn log ───────────┘
                                       └─ Shuffle / Swap
                                       ▼
                              This week · Trip packing · Insights
```

Entry point after first run is always **Today's fit**. Everything else is reachable in one tap from the four-tab bar: Today · Closet · Ask · Insights.

---

## 1. Onboarding (3 screens)

**Flow** — Value card → permissions (camera, location for weather, optional calendar) → "Scan 10 items to start" primer.

- Each permission is asked *at the moment it pays off*, not upfront in a block. Camera is asked on the scan screen; weather when the first fit is generated; calendar only when the user opens This week.
- Skippable. A skipped permission degrades gracefully: no location → user picks a city once; no calendar → occasion chosen manually per day.

| State | Treatment |
|---|---|
| Empty | n/a — onboarding is content, not data. |
| Loading | n/a. |
| Error (permission denied) | Inline Ink card under the button: "Camera is off. ClosetAI can't catalogue without it — open Settings, or add items manually." Two actions: *Open Settings* (Blueberry), *Add manually* (ghost). Never a dead end. |
| Review | Final card summarises what was granted before continuing. |

---

## 2. Scan closet

**Flow** — Camera viewfinder → user points at a shelf or pile → auto-capture when the frame steadies → detection runs → **Review detected items** → items land in the grid. Loop: capture → review → capture again, with a running count ("14 items so far").

**Camera screen**
- Live viewfinder, Lime reticle, one-line coaching hint that changes with conditions: "Move back a little" · "Too dark — open a curtain" · "Hold steady".
- Capture button 64px, Blueberry. Shutter is also volume-key.
- Bottom-left: thumbnail stack of this session's captures; tapping opens Review.

| State | Treatment |
|---|---|
| Empty (first ever) | Full-screen primer over a dimmed viewfinder: three hatched garment placeholders showing good framing, "One shelf at a time works best." Dismisses on first capture, never returns. |
| Loading (detecting) | Stay on the captured frame. Detected garments outline in with a Lime stroke one by one, each with its guessed label fading in beside it. Count ticks up. No blocking overlay — the user can keep shooting; detection queues. |
| Error — nothing found | Paper card: "No garments in that shot." Cause line ("The frame was mostly wall") + *Retake* (Blueberry) and *Add manually* (ghost). |
| Error — offline | Ink banner: "Saved 8 captures. They'll be tagged when you're back online." Captures persist locally; the closet shows them as pending tiles. |
| Error — blurry / low light | Caught pre-detection: "Too blurry to tag" with *Retake*. Cheaper than a wrong tag. |
| **Review** | See below — the most important screen in the app. |

---

## 3. Review detected items

The gate between AI output and the user's closet. Never skipped, never auto-confirmed.

**Flow** — Vertical list of detected garments. Each row: cut-out thumbnail, editable name, and the tag set the AI assigned (category, colour, fabric, fit, season). Tags are chips; tap to edit, swipe the row to delete. Confidence is expressed in *presentation*, not a percentage:

- **Confident** — tags shown solid, no prompting.
- **Unsure** — the specific tag is outlined in Tomato with a question: "Linen or cotton?" and two tappable answers. Only the uncertain tag is flagged, never the whole row.
- **Duplicate suspected** — row collapses under an existing item: "Looks like your navy crew — same item?" with *Same* / *Different*.

Sticky footer: "Add 14 items" (Blueberry, full width) + item count. Secondary: *Discard batch*.

| State | Treatment |
|---|---|
| Empty | Can't be reached empty — no detections routes to the scan error state instead. |
| Loading | Rows stream in as detection completes; skeleton rows are hatched tiles at the real row height so the list never jumps. |
| Error (a single row failed) | That row shows "Couldn't tag this one" + *Tag manually* / *Remove*. The batch still commits. |
| Review | This screen *is* the review state. Nothing enters the closet until the footer button is tapped. |

---

## 4. Today's fit (home)

**Flow** — Open app → weather + calendar context row → one outfit, four garments, three reason tags → *Wear this* / *Shuffle* / ♥ save. "Wear this" logs the wear and returns a small confirmation, which also feeds cost-per-wear and the "unworn since" clock.

- The **reason tags** are non-negotiable: every suggestion carries its why ("18° breeze", "unworn 24 days", "pitch-ready"). A recommendation without a reason is not shipped.
- Shuffle is instant — the next two candidates are precomputed on open.

| State | Treatment |
|---|---|
| Empty — under 10 items | No fake outfit. Card: "Add a few more pieces and I can dress you. 6 of 10." Progress bar in Lime + *Scan more* (Blueberry). |
| Empty — enough items, nothing wearable | "Everything that fits today's weather is in the wash." Offers the closest option with the caveat named, plus *Show anyway*. |
| Loading | Garment slots appear as hatched tiles at final size; outfit name and match pill are skeleton bars. Layout is identical to the loaded state, so nothing reflows. ~1s ceiling; past that, a single line: "Checking today's weather…". |
| Error — no weather | Fit still generates. Weather tile reads "Weather unavailable — styled for 18°" and is tappable to set it manually. Degrade, don't block. |
| Error — generation failed | "Couldn't style today." *Try again* (Blueberry), plus the last saved outfit as a fallback below. |
| Review | Implicit: the suggestion is a proposal. *Wear this* is the accept; Shuffle is the reject; ♥ is "not today, but yes". Rejections are the training signal. |

---

## 5. Ask for a look

**Flow** — Tap Ask → type or speak a request ("dinner, slightly overdressed, it's cold") → look returns with a written rationale + swap chips → *Wear this* or refine in follow-up.

- Follow-ups are conversational and keep context: "warmer", "less black", "without the boots".
- Swap chips are alternates for one slot, not whole new outfits — cheaper to evaluate.

| State | Treatment |
|---|---|
| Empty (before first ask) | Three example prompts as tappable chips: "Job interview" · "Cold rainy commute" · "Wedding guest, outdoors". Removes the blank-input problem. |
| Loading | Rationale line types in; garment tiles resolve one at a time in slot order. Cancel is always available. |
| Error — request not understood | "I didn't catch an occasion in that." Reflects back what it did parse ("cold — got that") and asks one narrowing question. Never a bare "try again". |
| Error — closet can't satisfy it | Honest: "Nothing formal enough for black-tie in your closet." Then the closest attempt + a short gap list ("a dark blazer would unlock 9 more looks"). Turns a failure into a useful answer. |
| Error — offline | Ask requires the model: "Ask needs a connection. Today's fit still works offline." |
| Review | The rationale *is* the review surface — the user judges reasoning, not just a picture. Swap chips let them correct one slot instead of rerolling everything. |

---

## 6. Closet grid

**Flow** — Filter chips (All / Tops / Denim / Shoes…) → 3-up grid → tap an item → item detail (photo, tags, last worn, cost-per-wear, wash status, edit, retire). Sort by last worn is the default power move. Long-press for multi-select (mark in wash, retire, delete).

| State | Treatment |
|---|---|
| Empty | Hatched tile pattern behind a centred card: "Your closet is empty." *Scan your closet* (Blueberry) + *Add one item manually* (ghost). |
| Empty (filter has no matches) | "No shoes catalogued yet" + *Add shoes* — scoped to the active filter, and one tap to clear it. |
| Loading | Grid renders hatched tiles at the exact 86px cell height; images fade in per tile. Filters are interactive immediately. |
| Error (image failed to load) | Tile keeps its hatched placeholder with a small retry glyph. The item's data is still usable — never hide a garment because its photo didn't fetch. |
| Error (pending tags, was offline) | Tile carries a Tomato dot; a top strip reads "8 items waiting to be tagged" → tapping resumes and lands in Review. |
| Review | Editing an item's tags is a mini-review: changes are staged and saved with an explicit *Save*, with Undo for 5s after. |

---

## 7. This week · Trip packing

**Flow** — Calendar-derived rows (day, occasion, one-line brief) → tap a day to preview and lock a fit → multi-day trips collapse into a packing list with an item count and a "covers 6 outfits" claim.

| State | Treatment |
|---|---|
| Empty — no calendar | "Connect your calendar and I'll plan ahead" + *Connect* / *Plan manually* (which lets the user name occasions per day). |
| Empty — clear week | Not a blank screen: shows weather-only briefs per day and one insight card. |
| Loading | Rows skeleton at full height, three at a time. |
| Error — calendar sync failed | Banner: "Calendar out of date (last synced Tuesday)" + *Retry*. Existing plans stay visible. |
| Error — trip too long for closet | "3 more days than your closet covers cleanly" + which category is short. |
| Review | Locked fits are the accept; a locked day is visually distinct (Ink border) from a suggestion. Trip packing lists are reviewed item-by-item with checkboxes before packing. |

---

## 8. Insights

**Flow** — Passive screen. Worn-percentage, untouched items, cost-per-wear leaders and laggards, and a shopping-gap list. Each stat is tappable into the filtered closet view that proves it.

| State | Treatment |
|---|---|
| Empty — under 2 weeks of wear data | "Two more weeks of wear data and this gets interesting." Shows what *is* known (item count, category split) rather than nothing. |
| Loading | Numbers roll from 0; the surrounding cards are already drawn at final size. |
| Error | Stats compute locally; failure is near-impossible. If a stat can't compute it's omitted, not shown as "—". |
| Review | Shopping-gap suggestions are proposals: *Add to list* / *Not interested*, and dismissals persist. |

---

## 9. Cross-cutting rules

**Loading** — always the shape of the answer at its final dimensions (hatched tiles + skeleton bars), never a centred spinner, never a layout that reflows on arrival. Anything over ~1s gets one plain-language line about what's happening.

**Error** — three parts, always: what happened, why (in the user's terms), and one primary fix. Errors are Paper/Ink cards with a Tomato accent, never full-screen. Partial failure never discards the whole batch.

**Empty** — no empty state is a dead end; each has exactly one primary action and shows what the screen *will* look like (hatched placeholders), so the value is legible before the data exists.

**Review** — any AI write to the closet, the calendar, or a shopping list passes a human gate. Confidence is communicated as a targeted question about the uncertain field, not a percentage. Undo is available for 5 seconds after every commit.

**Offline** — capture, browse, Today's fit (from cache) and Insights all work. Detection and Ask queue and resume, with a persistent Ink banner stating what's waiting.
