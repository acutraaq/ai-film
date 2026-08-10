# CLAUDE.md — DTD Townhall 2026 "Jalinan Merdeka"

This file gives Claude Code full context on this project so it doesn't need
re-briefing every session. Read this in full before doing any work here.

---

## 0. Project Snapshot

| | |
|---|---|
| **Client** | EPF (Employees Provident Fund) — Malaysian statutory body |
| **Division** | DTD (Digital Technology Division) |
| **Owner** | Izzat, DAID (Digital Architecture & Innovation) |
| **Event** | DTD Townhall 2026 |
| **Theme** | "Jalinan Merdeka" (authored by Izzat) |
| **Date/Time** | 28 August 2026, 9:00–10:30 AM |
| **Venue** | Dewan Perdana |
| **Dress code** | Baju Kebangsaan, Malaysia flag colours |
| **Commitment** | Izzat promised his boss AI would be *visibly* implemented in the Merdeka concept — the opening video is the proof point. Do not let it become decorative; the AI-native workflow must be evident in the final cut. |

DTD's seven departments (logos: white on transparent, all 8 files incl. DTD
itself are confirmed and final — never regenerate or reprompt these):
DAID · DCSD · DDD · DESD · DID · DSD · DSMD

---

## 1. Theme Architecture (do not renegotiate without Izzat)

Three pillars, in this order, mapped to video Acts 1–3:

1. **Jalinan** — interconnected systems; data integration; cloud + AI +
   automation weaving cross-departmental operations. → **Act 1**
2. **Merdeka** — digital liberation from manual processes and legacy
   systems. → **Act 2**
3. **Kesejahteraan Dinikmati** — the resulting smooth operations and
   well-being for org and staff. → **Act 3**

---

## 2. Active Deliverables

### 2.1 Opening / Entrance Video — 5 minutes, hybrid narrative-then-trailer

**Working documents**:
- `DTD_Opening_Video_Generation_Guide.md` — current shot-by-shot generation guide (24-shot Master
  Shot Package, Style Bible, Reference Elements, per-shot prompts). This is the live doc for Phase 4
  (keyframes) and Phase 5 (video); Prologue is already generated. Treat it as the working source for
  shot content — see §11 for known gaps against this file that still need Izzat's call.
- `Jalinan_Merdeka_Hybrid_Narrative_Package.docx` — an earlier alternative version (real-filmed
  live-action + Bahasa Malaysia VO script + narrative-handoff structure). Reviewed and **not
  adopted** — this project stays fully AI-generated per the original Master Shot Package. Several of
  its technical ideas (the ~15s single-generation ceiling, Start Frame Prompt discipline, Colour State
  Logic, the 3-part live-operated entrance build) were folded into the Generation Guide instead. Keep
  the docx only for its VO line reference if a Bahasa Malaysia script is needed later — don't resurrect
  its live-action shoot plan.

**Locked arc (do not reorder):**

```
Prologue (1957 ↔ 2026 time-jump, glitch/timewarp)
  → 2s silent black screen (transition handoff)
  → Act 1 / Jalinan  — DTD network forming, dept logos composited in post
  → Act 2 / Merdeka  — digital liberation beats grounded in real DTD workflows
  → Act 3 / Kesejahteraan Dinikmati — real DTD metric, Menara KWSP aerial
    dawn shot (EXCLUSIVE to this act), hibiscus bloom, animated
    Jalinan Merdeka logo as final frame
```

**Prologue — finalized spec:**

- Black screen (2s, silent) → "1957" pops with a Merdeka celebration clip (2s)
- Year increments through **every single year in order**, 1957→2026, no
  skipping, accelerating toward the end
- Background montage progresses era-by-era (1957 → 1963 → 1975 → 1998 →
  2015 → 2026) — never static 1957 imagery throughout; montage runs
  **concurrently** with the year counter, not sequentially before it
- Merdeka-era flag colours gradually evolve into the cyan digital-network
  palette across the decades
- Ambience colour shifts era-by-era; glitch intensity increases approaching
  2026
- Sound: digital year-tick and glitch sounds only — **no music, no
  chanting, no crowd audio**
- **Handoff frame**: "2026" stable, scattered independent cyan
  circuit-line fragments radiating from random points/directions across the
  frame (not emanating from the numeral) — see reference stills in this
  project's image set
- Glow/bloom tightly constrained to digit edges; surrounding background
  stays genuinely dark — no frame-wide light bleed
- Cuts to black → 2s silent black beat → Act 1 begins

**Key locked decisions:**

- Menara KWSP aerial dawn shot is **exclusive to Act 3** — never in the
  prologue.
- **Updated 2026-08-10**: CDTO of DTD appears as a character in a
  trailer-style hype ending. Claude *does* build this element as part of
  the Generation Guide — see `DTD_Opening_Video_Generation_Guide.md`
  Shots 24–25 (Entrance Build + Hold Loop, a 3-part live-operated
  ignition/loopable-build/resolve structure) and Shot 26 (Final Lockup &
  Venue Cue, the live-venue cue sheet for the actual physical entrance).
  Superseded the earlier "Izzat handles this himself" rule.
- Department logos are **always composited in post** over AI-generated
  base-layer network footage. Never prompt logos or wordmarks into a
  generation model.
- Digit accuracy is the highest-risk failure mode for this video: models
  garble year numerals under motion blur/glitch. **Mitigation**: generate
  a clean plate, composite real typeset years in After Effects. Do not
  trust a generated numeral as final.

### 2.2 Poster / Banner

- Landscape digital poster
- Visual language: dark navy-black digital glitch aesthetic, sparse cyan
  circuit-line artifacts near corners, clean dark centre, CRT scanlines,
  chromatic aberration — **understated, not overwhelming**
- Full-width KL wireframe skyline band along the bottom edge
- **Background artwork only** — no text, no logo, no reserved zones.
  All overlays (logo, event details, title lockup) are added manually
  afterward in Canva.
- Canva brand template ID `EAHQxvmPn-0`:
  https://www.canva.com/d/LdQ8k_r2qLQyDK-
- Existing backdrop reference: cream/beige background, grayscale crowd
  silhouette, red hibiscus, circuit-line frame, KL skyline line-art,
  navy/red/gold wave banding, Malaysia MADANI logo
- **Gotcha**: `create-design-from-brand-template` produces a multi-page
  presentation file, not a single-page poster — isolate the target page
  manually.

### 2.3 Countdown Montage Video — 15 seconds

- Continuously morphing KL cityscape as persistent background — one
  unbroken seamless transformation, never discrete clips/cuts
- Crowd figures visibly Malaysian, multiracial, period-appropriate attire
  evolving across decades
- Horizontal light-trail streaks: thin, short, secondary only — never
  full-frame smearing, never obscuring numerals or cityscape

---

## 3. Non-Negotiable Principles

1. **Never prompt logos or wordmarks into AI generation.** Always
   composite official brand assets (departments, event lockup, MADANI
   logo) in post-production.
2. **Digit garbling is the #1 risk** in any year-counting sequence.
   Clean plate + After Effects typeset composite is the only reliable
   fix — don't ship a raw generated numeral.
3. **Glow containment**: generation models default to excessive bloom.
   Prompts must explicitly constrain glow to digit edges and negatively
   constrain frame-wide light overflow.
4. **Circuit-line direction**: horizontal-only lines read as weak.
   Radiate outward in all directions, or use random independent
   fragments from random origins across the frame.
5. **Draft-first discipline**: always generate at 720p draft before
   committing to full resolution.
6. **Montage concurrency**: background era montage plays *while* the
   year counter runs, never as a separate sequential beat.
7. **Copyright-triggering language to avoid in prompts**: no "Jalur
   Gemilang," no named flags/landmarks by proper name, no
   "photorealistic archival footage" phrasing.

---

## 4. Workflow & Approach

- **Iterative prompt refinement**: Izzat shares visual references →
  Claude proposes prompts → Izzat gives specific feedback (direction,
  intensity, composition) → Claude rewrites → repeat until locked.
- **Post-production separation**: AI generates base-layer plates only;
  logos, text, and brand assets are always composited afterward in Canva
  or After Effects.
- **Style Bible first**: lock palette, typography hierarchy, motion
  grammar, and texture language before production starts on any new
  asset stream.
- **Media upload requirement**: references must go through
  `media_upload_widget` to obtain a `media_id` — passing a raw URL does
  not work with Higgsfield.

---

## 5. Full Production Pipeline (Storyline → Storyboard → Generation)

> This governs any new shot sequence or asset stream in this project.
> Never skip a phase. Never generate video without a signed-off Shot
> Table row. Never spend credits without an explicit go-ahead for that
> stage.

**Phase 1 — Brief** (no tool calls): objective, audience, runtime,
platform/ratio, tone, must-include beats, hard constraints. Restate as a
5-line brief, get a yes.

**Phase 2 — Storyline** (no tool calls): 2–3 distinct narrative angles
(not variations of one), each with Logline / Structure (Hook–Turn–
Payoff–CTA) / Why it works + risk. User picks one → write and lock the
Style Bible.

**Phase 3 — Shot Table** (no tool calls): break the chosen storyline
into shots, default 4–6s each. Output as a markdown table:

| # | Beat | Duration | Shot & camera | Subject / action | Audio | Continuity refs | Model |
|---|------|----------|---------------|-------------------|-------|------------------|-------|

Rules: shot count × duration within ±15% of target runtime; every
recurring person/place/object gets a Continuity ref ID (§6); adjacent
shots vary camera grammar; flag high-AI-risk shots (fine hand work,
dense readable text, crowds of named individuals, precise logos) with a
safer alternative framing. **Get sign-off before generating anything.**

**Phase 4 — Keyframes**: generate the start frame for every shot before
any video. Iterate stills until locked, then animate.

**Phase 5 — Video**: animate approved stills only. Batch, poll, present
once (§7).

**Phase 6 — Assembly**: edit sheet — shot order, in/out trims,
transition notes, VO script with timecodes, music direction, on-screen
text/lower-thirds. Note explicitly what happens outside Higgsfield
(After Effects composites, Canva overlays).

---

## 6. Continuity Architecture

| Need | Mechanism | Notes |
|---|---|---|
| Reusable specific person's face, solo shots | Soul (`show_characters`, action=train) | 5–20 photos, ~10 min, ONE person per generation |
| Multiple subjects/props/locations, instant setup | Reference Elements (`show_reference_elements`, action=create) | Single image each, multiple refs per generation — **default choice** |
| Generic talent | Style Bible + identical wardrobe/appearance text in every prompt | Cheapest, weakest consistency |

Beyond identity: chain frames. The end frame of shot *n* becomes the
start frame of shot *n+1* wherever the cut is continuous, via `end_image`
where the model supports it.

---

## 7. Higgsfield Tool Discipline

- **Never hardcode model IDs/capabilities from memory.** Call
  `models_explore` first each session; select against returned
  `parameters`, `medias[].roles`, `aspect_ratios`, duration ranges.
- Selection heuristics (verify against catalogue each time):
  - Cinematic narrative → **Cinema Studio** family (required for the
    Prologue's multi-shot compound action)
  - Identity/product consistency across shots → reference-driven model
    exposing `image_references`
  - Start-frame animation, fast iteration → turbo/fast variant, 720p
  - DTC/product ads → Marketing Studio with an explicitly chosen preset
  - Stills, 4K/legible text/diagrams → Nano Banana Pro
  - Portraits/editorial/character → Soul class
- **Preflight cost** (`get_cost: true`) before any batch; report total
  credits before submitting.
- **Draft first**: low resolution, short duration. Upscale
  (`upscale_video` / `upscale_image`) only shots that survive review.
- **Batch** independent shots via `generate_image_batch` /
  `generate_video_batch`, one item per shot, `index` = Shot Table number.
  Use `count` only for variants of one identical prompt.
- **Poll** with `jobs_wait` in groups of ≤12. Present with **one**
  `show_generation_by_ids` call — never loop `job_display` per shot.
- **Local files** → `media_upload_widget` (chat attachments are not
  readable by the connector). **Web URLs** → `media_import_url`, then
  pass the returned `media_id`. Never pass a raw `https://` URL as
  `medias[].value`.
- **Aspect ratio always explicit** on every call.
- `use_unlim` only if the user explicitly asks for free-trial
  generations.
- If a tool returns `adjustments`, apply them. If it returns
  `recovery_tool`, call it immediately without narrating or asking.

**Prompt structure** (fixed order — models weight the front):

```
[Subject + state] → [Action, one verb] → [Framing & camera move] →
[Environment] → [Lighting] → [Lens/grade] → [STYLE BIBLE] → [Negatives]
```

- One action per shot — two verbs produces mush; split into two shots.
- Camera move belongs in the video prompt, not the still prompt.
- Concrete nouns over adjectives.

---

## 8. Reference Assets in This Project

- `/mnt/project/openingshot1.png` … `openingshot6.png` — locked prologue
  reference stills (2026 handoff frame variants, 1957 celebration frame,
  era-transition composite frames with year stacks). Treat these as
  ground truth for glow containment, circuit-fragment placement, and
  era-blend colour grading when writing new prompts.
- Menara KWSP reference photo — `media_id:
  c6e4d9ed-4c6e-40ae-aae4-641f35005905` (IMG_2534.jpeg), for Act 3 aerial
  dawn shot generation only.

---

## 9. Output Conventions

- Storylines and shot tables render **in chat** as markdown tables —
  don't file them unless asked.
- Deliverables the user takes elsewhere (final script, edit sheet,
  prompt pack) go to a file in `/mnt/user-data/outputs/`.
- Every generation batch gets a short review note: what worked, what
  drifted from the Style Bible, the specific prompt change for a re-roll.
  Don't just show the pictures.
- Keep the shot table restated/updated in-thread whenever it changes.

---

## 10. Guardrails

- Uploaded likenesses require confirmation the user has rights to use
  them.
- This is corporate government-agency work: AI-generated footage should
  be disclosed where the audience would reasonably expect it — flag once
  per project, don't repeat.
- Never reintroduce the Jalur Gemilang by name or literal flag imagery in
  prompts; never claim "archival footage" framing for generated content.

---

## 11. Current State & Open Items (as of 2026-08-10)

**Fixes applied to `DTD_Opening_Video_Generation_Guide.md` this session** (audit found these against
its own stated ~15s generation ceiling and internal consistency):

- Shot 1 (Office & Ignition) was written as one 17s continuous render, exceeding the ceiling — split
  into chained sub-shots 1a/1b/1c.
- Shot 23 (Final Lockup & Venue Cue) was referenced from Shots 21–22's compiling note but never
  written — added the missing live-venue cue sheet section.
- The doc's own "27 actual Higgsfield generations total" didn't reconcile with its shot-by-shot math
  — corrected to 26, with the arithmetic shown inline.
- Added a ⚠ risk flag + fallback split (8a/8b) for Shot 8, which sits exactly at the 15s ceiling with
  compound action but had no risk callout (unlike Shot 19, which got one at 14s).
- Added a documentation-gap note on the Prologue's 3b motion assembly (no duration recorded, no
  ceiling risk-flag, despite being generated already and being the most complex NETWORK render in the
  project).
- Added a clarifying note that "LIVE-ACTION" in that doc is a style/mode tag, not a production method
  — every LIVE-ACTION-tagged shot is still 100% AI-generated via synthetic Reference Elements, no real
  actors/casting/consent involved.
- Reformatted Shot 4 for consistency with the other composite-overlay shots (explicit `[Animation]`
  label).

**Decisions made 2026-08-10, all four now actioned in `DTD_Opening_Video_Generation_Guide.md`:**

1. **CDTO entrance scope — keep, rule was outdated.** Claude builds this element after all (see §2.1
   above). No change needed to Shots 24–25/26 (renumbered from 21–23 by the fixes below) — they stay
   as-is.
2. **Act 3's missing locked content — closed with 3 new shots.** Added Shot 18 (Real DTD Metric — a
   composited-in-post number, same digit-accuracy discipline as the Prologue's year counter), Shot 19
   (Menara KWSP Aerial Dawn — driven by the reference photo `media_id:
   c6e4d9ed-4c6e-40ae-aae4-641f35005905`, exclusive to this act), and Shot 20 (Hibiscus Bloom). The 4th
   locked element — animated Jalinan Merdeka logo as final frame — was already satisfied by the
   existing entrance/venue-cue ending; no new shot needed for it.
3. **Runtime target — 5:00 confirmed correct, guide still runs short.** Summing the Generation Guide's
   stated durations (including the 3 new Act 3 shots, excluding the Prologue's unrecorded length and
   the CDTO's variable live walk) lands around 2:50–3:00 — roughly a 2-minute shortfall against the
   locked 5:00 target. **Still open**: this needs new creative content (more vignettes, longer beats,
   or an additional sequence) to close the gap — not something to solve by padding existing shots.
   Flagged inline in the Generation Guide's §0.
4. **Locked reference stills — now referenced.** The Generation Guide's Prologue section (§3) now
   points to `openingshot1.png`–`openingshot6.png` as the approved ground truth for glow containment,
   circuit-fragment placement, and era-blend grading.

**Renumbering note**: adding the 3 new Act 3 shots shifted every shot from the old Shot 18 onward up
by 3 (old 18→21, 19→22 [Reveal], 20→23, 21→24 [Entrance], 22→25, 23→26 [Venue Cue]). The Generation
Guide is internally consistent with the new numbers throughout — always check that file directly for
current shot numbers rather than any earlier chat reference.
