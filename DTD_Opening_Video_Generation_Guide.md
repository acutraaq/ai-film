# DTD Townhall — "Jalinan Merdeka" Opening Video
## Generation Guide — Reference Elements, Prologue, Shot Prompts, Workflow

Status: **planning/reference only** — nothing has been generated in Higgsfield yet. Use this
document when you're ready to start Phase 4 (keyframes) and Phase 5 (video).

---

## 0. Canon Confirmation

- **Base structure**: 24-shot Master Shot Package (Style Bible, timing, Reference Elements per
  Section 4 of the source doc) — LOCKED.
- **Numbering — FINAL**: the original "Ambient Intro" (3s black, ambient-only) is gone, replaced by
  the **1957→2026 numeral Prologue**, which now sits **outside the main numbering** as the intro /
  "Shot 0." Every shot from the source doc's old Shot 2 onward **shifts down by one**. The Prologue
  keeps its own locked audio spec (digital year-ticks + glitch only, no ambient soundscape); the new
  Shot 1 (Office & Ignition)'s ambient soundscape begins fresh right after the Prologue's 2s black beat.

**Renumbering map** (old doc # → new #, ✅ = already generated):

| New # | Shot | Old # |
|---|---|---|
| — (Shot 0 / intro) | Prologue 1957→2026 ✅ | was Shot 1, now replaced/moved |
| 1 | Office & Ignition | 2 |
| 2 | Cable → Fibre | 3 |
| 3 | Diagram → Data | 4 |
| 4 | The AI Moment | 5 |
| 5 | Handoff A | 6 |
| 6 | Handoff B | 7 |
| 7 | Text: JALINAN | 8 |
| 8 | The Grind | 9 |
| 9 | "Dah?" Exchange | 10 |
| 10 | Reclaimed Time | 11 |
| 11 | Text: MERDEKA | 12 |
| 12–17 | Kesejahteraan Vignettes (6) | 13–18 |
| 18 | Real DTD Metric | — (new, added for CLAUDE.md's locked Act 3 requirement) |
| 19 | Menara KWSP Aerial Dawn | — (new) |
| 20 | Hibiscus Bloom | — (new) |
| 21 | Text: KESEJAHTERAAN DINIKMATI | 19 |
| 22 | The Reveal: Songket Weave | 20 |
| 23 | Silence Tail | 21 |
| 24 | Entrance Build | 22 |
| 25 | Entrance Hold Loop | 23 |
| 26 | Final Lockup & Venue Cue | 24 |

- Generation-eligible shots (Text/Audio/Live-Venue need no AI generation): **Prologue (done), 1, 2,
  3, 4, 5, 6, 8, 9, 10, 12–20, 22, 24, 25** = 22 shots (12–20 now includes the 6 original vignettes
  plus 3 new Act 3 shots — see below), plus **2 composite overlay elements** (Shot 1's ignition
  flicker, Shot 9's automation dissolve) = 24 baseline generations. Shot 1 (17s, exceeds the ~15s
  ceiling as written), Shot 22 (14s, rides the ceiling), and Shots 24–25 (variable-length live
  entrance) are each built from 3 chained sub-shots instead of one continuous render (see §4) —
  **29 actual Higgsfield generations total** once sub-shots are counted individually (24 baseline +2
  for Shot 1's split +2 for Shot 22's split +1 for Shots 24–25's restructure from 2 shots into one
  3-part sequence).

- **New Act 3 content (added per CLAUDE.md §2.1's locked Kesejahteraan requirements)**: Shots 18–20
  (Real DTD Metric, Menara KWSP Aerial Dawn, Hibiscus Bloom) close 3 of the 4 locked elements that
  were missing from this guide. The 4th — "animated Jalinan Merdeka logo as final frame" — is already
  satisfied by Shot 26's existing lockup/`SELAMAT HARI MERDEKA` ending; no separate shot needed for it.

- **Runtime check, still open**: CLAUDE.md locks this video at 5:00. Summing this guide's stated shot
  durations (including the 3 new Act 3 shots, excluding the Prologue's unrecorded length and the
  CDTO's variable live walk) lands around **2:50–3:00** — a real shortfall of roughly 2 minutes against
  the locked target. Closing this needs new creative content (more vignettes, longer beats, or an
  additional act/sequence), not just padding — flag to Izzat before treating this shot list as final.

**Changelog**: incorporated several technical improvements from a since-reviewed "Hybrid Narrative"
version of this project — the ~15s single-generation ceiling, Start Frame Prompt discipline for
NETWORK/composite shots, explicit compositing coordination notes, the Colour State Logic subsection,
and the 3-part live-operated entrance structure (ignition/loopable-build/resolve). The Hybrid
version's other proposal — real-filmed live-action instead of AI-generated — was **not** adopted;
this guide stays fully AI-generated per the original Master Shot Package.

---

## 1. Style Bible (append verbatim to every prompt below)

**Updated 2026-08-10 — unified to a single mode tag project-wide.** NETWORK and LIVE-ACTION are
retired as separate photographic registers. Every shot in the film — Prologue onward, human beats
and AI-thread beats alike — now shares one continuous cinematographic language (the former NOLAN
tag). The previous three-register system created a visible seam between "the real world" and "the
AI thread"; this was working against, not for, the project's own locked commitment that AI presence
must read as unmistakable — a wardrobe change in accent colour within one consistent film reads
clearer than a jump between two different-looking productions. **Exception**: the Prologue (Shot 0)
was already generated under the old cyan-forward era-blend logic and is approved — left as-is,
flagged as a legacy visual register rather than retroactively reconciled (open item, see §11-style
note at point of use if this needs revisiting later).

### 1.1 Colour State Logic (single unified register — replaces the old NETWORK/LIVE-ACTION split)

The whole film now shares one photographic grammar (§1.2 below). What changes shot-to-shot is only
which accent colour occupies the "motivated practical source" slot in that grammar:

- **Default state (every shot without an active AI thread)**: warm amber is the motivated accent —
  window light, desk lamps, golden-hour, interior practicals. This is the resting state of the whole
  film, not a separate "live-action" look.
- **Dormant / uncertain**: cool, dim white-blue accent — used ONLY for the ignition flicker's doubt
  moment (Shot 1 composite overlay, pre-steady). Never appears anywhere else.
- **Cyan-active**: strong, saturated cyan accent — reserved exclusively for the AI thread once
  steadied: Shots 2, 3, 4, 9's dissolve, 22, 24, 25. This is the one deliberate exception to the
  default warm-amber accent, and it must read as an exception — the AI thread is still the single
  unmistakable beat the whole project is built to deliver, now made sharper by sitting inside an
  otherwise-consistent film rather than a whole separate register. Never white, silver, or grey once
  a shot is in this state. Nodes always brighter than connecting lines; any thread/node system stays
  legible at all times, generous negative space, never a dense tangle.

**Colour-matching note**: because it's now one continuous photographic language rather than two
productions cut together, grading is a single pass across the whole film — there is no longer a
"live-action vs. NETWORK" seam to reconcile in the grade, only the accent-colour exception above.

### 1.2 NOLAN mode tag (project-wide — every shot)
```
Practical-scale digital cinematography, large-format sensor feel, visible fine natural film grain,
no artificial digital sheen, no plastic/glossy CGI quality. Anamorphic 2.39:1 character throughout,
oval bokeh, horizontal flare only when motivated by a practical light source. Hard motivated key
light from camera-left as the single dominant source, deep shadow falloff into true shadow, no soft
shadowless ambient fill. Cool steel-blue ambient fill dominant in shadow zones; the motivated accent
light is warm amber by default (window, lamp, golden-hour) — EXCEPT in shots carrying an active AI
thread, where the motivated accent is strong saturated cyan instead, per §1.1's Colour State Logic.
Desaturated grade — cool blue-grey base throughout, restrained accent colour (amber or, in AI-thread
shots, cyan) only where the motivated practical source lands, never a full colour wash. Deliberate
weighted camera moves only, no floaty drift, no whip-pans; static/locked-off holds on key resolve
frames (e.g. a dormant screen, a held close-up). Physical camera weight, subtle grounded operator
character where handheld. Photoreal naturalistic skin tones and fabric texture where people are in
frame, contrast-heavy but never crushing facial detail. In AI-thread shots: near-monochrome deep
navy-black base with cyan as the sole motivated light source, thread/node system always legible,
never a dense tangle. NEGATIVE: no RGB chromatic-aberration glitch aesthetic, no full-colour neon
wash, no decorative flare beyond the one motivated source, no soft dreamy bloom, no fisheye, no
floating camera drift, no synthetic/video-game light quality, no readable fabricated text/UI/logos,
no crushed/clipped blacks losing all shadow detail, no uncanny-valley facial artifacts, no malformed
hands/fingers, no real named individuals, no dense tangled mass of lines at any scale in AI-thread
shots.
```
**Note on shot labels below**: many individual shot entries in §4 still carry their original
"(NETWORK, ...)" or "(LIVE-ACTION, ...)" parenthetical from before this unification — read these as
legacy category labels describing *content type* (an AI-thread beat vs. a human/office beat), not as
a still-separate photographic register. All of them now use the single NOLAN tag above; the AI-thread
ones simply trigger the cyan-accent exception in §1.1. A full label sweep of every shot heading is a
housekeeping pass still pending — the canon rule is what's in §1.1/§1.2, not the old parenthetical
text.

**Note on production method** (retained from the old LIVE-ACTION framing, still applies to every
human-beat shot): every shot involving Employee A, Colleague B, or generic characters is still 100%
AI-generated (Cinema Studio Video / Seedance 2.0) using the synthetic Reference Elements in §2. No
real actors, no real locations, no casting or consent paperwork required — that concern belongs only
to the actual CDTO entrance at the live event (Shot 26), which is not a generated shot at all.
```

---

## 2. Reference Elements — build these FIRST (before any shot)

Use `Higgsfield:show_reference_elements` (action=`create`), category `character`/`environment`.
These are single-image, multi-subject-per-generation elements — not trained Souls (multiple people
appear together in frame, which Soul can't do).

| Element | Category | Prompt (Nano Banana Pro, 16:9, draft first) |
|---|---|---|
| **Employee A** | character | "Generic Malaysian office worker, female, late 20s–30s, professional-casual attire with no visible branding or logos, warm and expressive but entirely synthetic/non-identifiable features, three-quarter studio portrait, neutral grey backdrop, soft even studio light for clean reference use." + NOLAN tag (default warm-amber accent) |
| **Colleague B** | character | "Generic Malaysian office worker, similar age range to a colleague, visibly distinct facial structure/build/hairstyle for two-shot clarity, same professional-casual wardrobe register, no branding, three-quarter studio portrait, neutral grey backdrop, soft even studio light." + NOLAN tag (default warm-amber accent) |
| **The Office** | environment | Generate 2–3 separate angle references, save all under one Element: (a) "Modern unpretentious open-plan Malaysian office, entry/reception area, desks, natural window light, no visible branding or logos" (b) "...desk cluster with monitors, mid-morning light" (c) "...glass-partition meeting area, natural light" — all + NOLAN tag (default warm-amber accent) |

**Workflow**: `models_explore(type:'image')` → confirm `nano_banana_2` params → `generate_image` at
draft res for each → review → `show_reference_elements(action='create', medias:[...])` once locked.
Get `get_cost:true` first and report total before generating.

---

## 3. Prologue (1957 → 2026) — Intro / Shot 0, outside main numbering — ✅ ALREADY GENERATED

**Documentation gap, non-blocking since this shot is already generated and approved**: no total
duration is recorded for the 3b motion assembly anywhere in this doc, and unlike Shot 22/24–25 it
was never risk-flagged against the ~15s ceiling despite being arguably the most complex single
NETWORK render in the project (continuous 6-era cross-dissolve + accelerating count + scaling
glitch). Record the actual generated duration here for the project record. If this shot ever needs
regeneration, apply the same chained-sub-shot discipline used for Shot 1/22/24–25 rather than one
continuous render.

**Digit-garbling risk is highest here** (per prior learnings) — do NOT rely on the video model to
render legible numerals under glitch/motion blur. Use the locked mitigation: generate clean
background *plates* with no numerals, then composite typeset year text in After Effects.

**Ground truth reference**: CLAUDE.md §8 locks `openingshot1.png`–`openingshot6.png` as the approved
reference stills for this shot (2026 handoff frame variants, 1957 celebration frame, era-transition
composite frames with year stacks). Match glow containment, circuit-fragment placement, and
era-blend colour grading in 3a/3b below against these — they're the approved look, not just prior art.

**3a. Background era plates** (Nano Banana Pro or Cinema Studio Image, stills, no text/numerals in
prompt):
| Era | Prompt core |
|---|---|
| 1957 | "Malaysian Merdeka independence celebration crowd, 1957, sepia-toned archival photography style, waving flags as motion-blurred abstract shapes (no readable flag detail), warm amber tone, grain, no legible text anywhere" |
| 1963 | "Malaysian street scene early 1960s, sepia-warm archival tone, period architecture and clothing, grain" |
| 1975 | "Malaysian urban scene mid-1970s, warm sepia tone transitioning cooler, grain" |
| 1998 | "Malaysian city scene late 1990s, transitional palette warm-to-cool, early digital-era signage as abstract blur, grain" |
| 2015 | "Malaysian city skyline 2015, cooling toward blue-cyan, subtle digital network line overlay beginning to appear, grain" |
| 2026 | "Malaysian city skyline dawn, full cyan digital network palette, circuit-line texture integrated into skyline silhouette, fine grain" |

Each plate: NOLAN tag (cyan-accent AI-thread exception), negatives: no readable text, no legible flag, no logos, no named
landmarks, no "photorealistic archival footage" phrasing (copyright-trigger term to avoid).

**3b. Motion assembly** (Cinema Studio Video — multi-shot/compound-action model, required for
this shot's continuous era-morph + accelerating year-tick):
```
[Subject] A continuous digital timeline accelerating from 1957 to 2026, background imagery morphing
era-by-era (1957→1963→1975→1998→2015→2026) concurrently with the count, not sequentially before it.
[Action] Opens on 2s black silence, then background and count begin together, accelerating toward
the end; glitch intensity and ambience colour shift increase per era; Merdeka-era flag colours
gradually evolve into the cyan digital network palette across the decades.
[Framing/camera] Static to very slow drift, centred compositional space reserved for numeral overlay
(numerals added in After Effects — do not render numerals in this generation).
[Environment] Layered era backgrounds per 3a, cross-dissolving.
[Lighting] Glow/bloom must stay tightly constrained to any bright element edges — no light overflow
bleeding across the frame; background remains genuinely dark between eras.
[Ending] Settles on the 2026 plate, then cuts to 2s silent black.
+ NOLAN tag (cyan-accent AI-thread exception)
[Negatives] No readable numerals rendered by the model (composited separately), no chanting/crowd
audio baked in, no named flag, no named landmark, no "archival footage" phrasing.
```
**Audio** (generate separately, `generate_audio` or licensed SFX — no music/chanting/crowd, per
locked spec): digital year-tick + glitch textures only, accelerating.

**3c. After Effects composite**: typeset "1957" → increment every year in order (no skipping) →
"2026" holds with scattered independent cyan circuit-line fragments radiating from random points
(not from the numeral itself). Clean typeface matching the project's title-card font (same as Shots
8/12/22).

---

## 4. Shot-by-Shot Prompts (Shots 1–26 — renumbered, Prologue is Shot 0 / intro; Shot 26 is the
live-venue cue sheet, not a generated shot)

Each entry: **Prompt** (ready to paste after selecting model) → **Model** → **Assets/Elements used**.
All follow Style Bible mode tag from Section 1; append the matching tag to every prompt below.

### Shot 1 — Office & Ignition (orig Shot 2) (NOLAN, 17s total) — ⚠ EXCEEDS THE ~15s CEILING, BUILD AS 3 CHAINED SUB-SHOTS

**At 17s in one continuous render this exceeds the ~15s single-generation ceiling applied everywhere
else in this doc.** It was already conceived as a three-part sequence — split it into 3 chained
generations instead of one, same discipline as Shot 22 and Shots 24–25.

**Updated 2026-08-10**: reassigned from LIVE-ACTION to the new NOLAN mode tag (§1) — this shot is
the film's first threshold beat (ordinary office morning tipping into the AI thread at ignition), and
the harder-contrast, cooler-graded NOLAN language fits that better than standard LIVE-ACTION
naturalism. All three sub-shots below use NOLAN, not LIVE-ACTION.

**[Shot 1a — Skyline, ~4s]** Wide static/slow-drift low angle on a KL-style skyline silhouette at
dawn, soft natural pre-dawn light. NOLAN tag. Ends settling toward frame-left/centre, ready to
match-cut or hard-cut into the office entrance. Elements: The Office (establishing angle).

**[Shot 1b — Arrival, ~7s]** Start frame: last frame of 1a, or a clean cut if the skyline doesn't
share the office's geometry. Medium tracking shot following Employee A from entrance to her desk,
40mm-equivalent, quiet near-empty office, soft natural window light breaking across desks. Ends as
she reaches her desk and begins to sit — that final frame becomes the start frame for 1c. Elements:
Employee A, The Office.

**[Shot 1c — Ignition Setup, ~6s]** Start frame: last frame of 1b. Settles into a medium close-up,
50mm-equivalent, as she finishes sitting, her monitor wakes, she looks at it, presses Enter. Final
2–3 frames: clean static well-lit angle on the monitor screen, soft-focus/ambiguous screen content
(composite layer added after) — this is the plate the Ignition composite below must match exactly.
No visible logos/branding, no readable monitor text. Elements: Employee A, The Office.

Model: **Cinema Studio Video** for all three (compound action within each sub-shot; hard-cut or
match-cut between 1a/1b/1c in the edit rather than one continuous render).

**Composite overlay (Ignition, After Effects layer)**:
**[START FRAME PROMPT]** A single still: dark, realistic office monitor in extreme close-up, matched
exactly to Shot 1c's final screen angle and desk lighting — screen surface dormant, faint reflective
sheen, no line traced yet. Cool ambient office light only, grain matching the plate, no synthetic
glow. Locks the exact geometry the thread will trace across.
**[Animation]** ECU on the screen surface, camera locked-off. A thin, subtle filament of light traces
itself across — not neon, not decorative. It flickers once, nearly fails to complete (dormant cool
white-blue, per Colour State Logic §1.1), then steadies and holds as a clean restrained cyan line. No
bloom spreading beyond the line itself.
Model: Nano Banana Pro (still) → animate short clip, or Cinema Studio Video short clip. NOLAN tag (cyan-accent AI-thread exception),
with the dormant-state exception noted above.
**[COORDINATION NOTE]** Do not generate this until Shot 1c's plate is generated/approved and its
exact monitor angle + desk lighting are known — this element must composite seamlessly onto that
specific plate, not a generic screen.

### Shot 2 — Cable → Fibre (orig Shot 3) (NOLAN — AI-thread beat, 6s)
```
The ignited cyan thread travels through a deep black void, continuously morphing — first a taut
cable-like line, then refining into a finer, faster fibre-optic pulse. Single continuous tracking
move alongside the thread, 40mm-equivalent anamorphic, gently accelerating as form refines. No
secondary detail in the void. Vivid saturated cyan throughout. Tight controlled motion blur trailing
the thread only, never full-frame streak.
```
Model: Cinema Studio Video or Seedance 2.0. Elements: none.

### Shot 3 — Diagram → Data (orig Shot 4) (NOLAN — AI-thread beat, 6s)
```
Continuous push-through move matched to Shot 2's momentum, 40mm-equivalent. The thread arrives at
and briefly traces an abstract cloud-architecture diagram — simple geometric nodes and lines,
legible and schematic, never literal software UI. Diagram liquefies back into a single travelling
thread of denser, faster data-light. Deep black void. Vivid saturated cyan.
```
Model: same as Shot 2 for lens/grade match. Elements: none.

### Shot 4 — The AI Moment (orig Shot 5) (NOLAN — AI-thread beat, 7s — hero beat, keep isolated)
**[START FRAME PROMPT]** A single still: one saturated cyan thread travelling through a deep
true-black void, just arriving at a fixed point in frame, generous negative space around it, fine
anamorphic grain, deep crushed blacks, no bloom beyond the thread itself. Locks the entry point and
framing before fan-out and mesh formation begin.
**[Animation]**
```
Tight push-in, 65mm-equivalent. The travelling thread fans into dozens of smaller threads,
reconverging into a pulsing dimensional neural-mesh of glowing nodes and connections — legible,
generous negative space, never a tangle. Mesh restructures itself 2–3 times in quick distinct
succession, nodes reconnecting to different neighbours each time, camera holds still through the
reconfiguration, one small reactive move as a single clean output thread exits frame at the end.
Nodes brightest, connecting lines dimmer; each restructure brightens briefly then settles. Deep
true-black void, vivid saturated cyan throughout, fully cyan-active.
```
Model: Cinema Studio Video (compound multi-beat action). Elements: none.

### Shots 5–6 — Handoff A & B: Directorial + Match-Cut Notes

**"Nobody is the hero alone."** No single shot in this pair should read as one person's solo
triumph — always at least implied collaboration or handoff, someone giving or receiving from someone
else, in every frame.

**Match-cut planning**: Shots 2–4 (the NETWORK chain: Cable→Fibre, Diagram→Data, AI Moment) and
Shots 5–6 sit in an alternating rhythm in the edit — a cable's line should be able to continue into a
hand gesture, a monitor's glowing edge should be able to continue into the next shot's framing. When
generating 5–6, frame the file-pass and screen-share moments with a clean graphic line (an outstretched
arm, a monitor edge, a folder's edge) roughly where the preceding NETWORK shot's thread exits frame,
so the editor has a genuine match-cut option rather than a hard cut.

### Shot 5 — Handoff A: File Pass + Screen Share (orig Shot 6) (NOLAN — human beat, 9s)
```
One continuous stabilised tracking shot, eye-level, 40mm-equivalent, moving between two adjoining
desk clusters in The Office, no cuts. Colleague B and one fresh generic character at adjoining desks:
one passes a physical folder/file to the other; in the same continuous move, arrival at a second pair
turning a monitor to share a screen — two handoffs in one unbroken take. Consistent daytime office
light. Always at least two people visible together, no readable text on any screen/document.
```
Model: Cinema Studio Video / Seedance 2.0. Elements: The Office, Colleague B (+ one fresh generic).

### Shot 6 — Handoff B: Glass Notes + Catch + Smile (orig Shot 7) (NOLAN — human beat, 9s)
```
One continuous take, camera drifting past a glass partition at eye-level (50mm-equivalent) then
settling into a medium close-up on a second person. A generic employee writes/annotates on the glass
partition (abstract gestural marks, no readable text); camera continues to a second employee at a
monitor who visibly catches something — small natural reactive expression of noticing/solving — then
a small genuine satisfied smile. Style Bible daytime office light matching Shot 5.
```
Model: same as Shot 5. Elements: The Office, one to two fresh generic characters.

### Shot 8 — The Grind (orig Shot 9) (NOLAN — human beat, 15s)

**⚠ Sits exactly at the ~15s ceiling with compound action (main take + 2–3 integrated insert cuts) —
same risk profile as Shot 22's 14s, which got split. This is a single continuous performance beat, so
splitting it upfront would hurt the naturalism; instead, have a fallback ready.**
```
One continuous take, medium shot, eye-level, 50mm-equivalent, on Employee A at her desk later in the
day, with 2–3 quick natural insert cuts to her screen (copy/paste, loading spinner, approval window)
integrated into the same generated scene. Dry recognisable repetitive digital work, not exaggerated —
tired and familiar. Ends on her checking a wall clock or phone (reading 5:47 PM), a small underplayed
sigh. Later-day light, slightly warmer/dimmer than Shot 1's morning light. No slapstick, no
exaggerated frustration, screen content abstract.
```
Model: Cinema Studio Video (needs the integrated insert-cut behaviour). Elements: Employee A, The Office.
**[FALLBACK if generation degrades or fails at full length]**: split into 8a — main desk performance,
no insert cuts, ~10s — and 8b — the 2–3 screen insert cuts, generated and/or composited separately,
~5s, cut into 8a in the edit rather than baked into one render.

### Shot 9 — "Dah?" Exchange (orig Shot 10) (NOLAN — human beat + cyan-accent AI overlay, 11s)

**UPDATED — now carries spoken dialogue** (source-script beat, called the strongest moment in
either version). Since AI-generated lip-sync is a known high-risk failure mode, build this as a
two-stage pipeline rather than one generation with baked-in dialogue.

**[Stage A — base video, no dialogue attempted]**
```
Two-shot / shot-reverse-shot, static or minimal stabilised movement, 50mm-equivalent, cutting
naturally between Employee A and Colleague B in the same generated scene. Colleague B notices
Employee A's fatigue, steps over, clicks something on her screen. Employee A looks at the now-clean
screen, then up at Colleague B — a small, natural mouth movement as if asking a short question, kept
loose and unforced rather than a precise scripted shape. Colleague B responds with a small knowing
nod and smile. Matches Shot 8's later-day lighting.
```
Model: Cinema Studio Video. Elements: Employee A, Colleague B, The Office.

**[Stage B — dialogue audio]**
```
Single short line, Bahasa Malaysia, casual/underplayed delivery, slightly awkward rather than
triumphant: "Dah?" — spoken as a genuine question, not performed for camera.
```
Model: `generate_audio` (list voices first, pick a natural conversational register, not broadcast/VO
tone).

**[Stage C — lip-sync]**: `sync_so`, syncing Stage A's video to Stage B's audio line on Employee A
only. Review carefully — if the sync artifacts on her mouth are visible/uncanny at normal playback
speed, fall back to a **three-quarter or over-the-shoulder angle** on Employee A for this beat
(mouth less scrutinised on camera) rather than a direct close-up, and re-attempt sync at that angle
before considering a non-dialogue fallback.

**[Fallback if lip-sync remains unusable]**: keep Stage A as generated, play Stage B's audio line
under it un-synced (the question reads fine from tone/timing alone in an over-the-shoulder framing),
or revert to the original silent/expression-only version — do not force a bad sync into the final cut.

Model: Cinema Studio Video. Elements: Employee A, Colleague B, The Office.

**Composite overlay (Automation Dissolve, After Effects layer)**:
**[START FRAME PROMPT]** A still matching the live-action plate exactly: the monitor showing the
stack of repetitive elements (loading icon, approval window, login prompt) mid-task, natural office
lighting, same lens character and grain as the plate, no dissolve yet. Locks the exact screen content
and framing the ribbon dissolve will clear.
**[Animation]** Medium close-up on the monitor, static, matched screen angle — stack of repetitive
on-screen elements dissolves into flowing cyan ribbon energy, particles briefly hold the shape of
what's clearing before dispersing to a single clean completed screen state. NOLAN tag (cyan-accent AI-thread exception, cyan-active
state — nothing here is "dying," it's resolving, so no dormant state needed), ribbon-in-motion
language consistent with Shot 4.
**[Negatives]** No AI-generated readable UI text — any on-screen text/interface visible before or
after the dissolve should be the live-action plate's own real screen content, not model-generated.
**[COORDINATION NOTE]** Do not generate until Shot 9's live-action plate is shot/approved and its
exact screen angle + lighting are known.

### Shot 10 — Reclaimed Time (orig Shot 11) (NOLAN — human beat, 13s)
```
One combined stabilised tracking take, eye-level, 40mm-equivalent, through a slightly more relaxed
corner of The Office. Employee A, Colleague B, plus fresh generic characters collaborating — pointing
at a whiteboard, quiet shared laugh, one helping another think something through. Visibly lighter and
warmer in energy than Shot 8. Warmer softer "relief register" light. No overacting, no readable
whiteboard text.
```
Model: Cinema Studio Video / Seedance 2.0. Elements: Employee A, Colleague B, The Office, fresh generic characters.

### Shots 12–17 — Kesejahteraan Vignettes (orig Shots 13–18) (NOLAN — human beat, 5s each, no saved Elements needed)

| # | Prompt core | Camera |
|---|---|---|
| 13 | Generic Malaysian customer at a service counter or looking at a phone, relieved quietly pleased expression as a task completes simply/quickly. Bright neutral daylight. | Medium shot, eye-level, 50mm, static/gentle |
| 14 | Generic employee arriving home, greeted warmly, warm interior doorway setting. Golden early-evening light. | Medium shot, eye-level, 50mm |
| 15 | Generic mother figure glancing at her phone, small genuine smile, phone content abstract. | CU–MCU, eye-level, 65mm |
| 16 | Generic small-business owner, relieved and satisfied as something processes smoothly, small shop/stall setting. | Medium shot, eye-level, 50mm |
| 17 | Older generic employee mentoring a younger one, warm and attentive, office/casual setting. | Medium shot, eye-level, 50mm |
| 18 | Generic young Malaysian looking out at a KL-style skyline with quiet optimism, generic skyline only, no specific landmark emphasised. | Medium-wide, static, low eye-level, 35mm, skyline visible beyond |

All six: NOLAN tag (default warm-amber accent), no fabricated readable text anywhere. Model: Seedance 2.0 or Cinema Studio
Video (single-beat shots, no continuity element needed — batch all 6 together as independent items).

### Shot 18 — Real DTD Metric (NEW — closes a CLAUDE.md §2.1 locked Act 3 requirement) (NOLAN — human beat, ~5s)

Same digit-accuracy discipline as the Prologue: never trust a model-rendered number for a real
figure. Generate the context plate only; composite the actual metric in post.
```
An employee glancing at a wall-mounted dashboard display or monitor in The Office, small genuine
satisfied nod/reaction, natural daytime light, screen/display content deliberately soft-focus and
abstract — no readable numbers, labels, or charts rendered by the model. Medium shot, eye-level,
50mm-equivalent.
```
Model: Cinema Studio Video / Seedance 2.0. Elements: Employee A or a fresh generic employee, The Office.
**[COORDINATION NOTE]** Confirm the specific real DTD metric and figure with Izzat, then composite it
into the display in post (After Effects) — do not render any numeral or label as part of this
generation.

### Shot 19 — Menara KWSP Aerial Dawn (NEW — closes a CLAUDE.md §2.1 locked Act 3 requirement, exclusive to this act) (NOLAN — human beat, ~6s)

A specific, real, identifiable landmark — do not prompt it from text description alone.
```
Aerial dawn shot of Menara KWSP, slow drone-style rise or gentle orbit, warm dawn light breaking
across the tower, soft golden-blue atmosphere, photoreal detail, no other named buildings or
landmarks in frame.
```
Model: Cinema Studio Video, or a reference-driven model exposing `image_references` (per CLAUDE.md
§7). Elements: none saved — pass the Menara KWSP reference photo (`media_id:
c6e4d9ed-4c6e-40ae-aae4-641f35005905`, IMG_2534.jpeg) directly as an image reference so the real
building reads accurately.
**[COORDINATION NOTE]** This shot only ever appears here — CLAUDE.md explicitly locks it out of the
Prologue.

### Shot 20 — Hibiscus Bloom (NEW — closes a CLAUDE.md §2.1 locked Act 3 requirement) (NOLAN — human beat, ~4s)
```
Macro close-up on a red hibiscus in full bloom, petals gently moving in a light breeze, soft natural
daylight, shallow depth of field, warm naturalistic colour.
```
Model: Cinema Studio Video / Seedance 2.0. Elements: none.
**[Negatives]** no literal flag imagery, no named-landmark background, no fabricated text.

### Shot 22 — The Reveal: Songket Weave (orig Shot 20) (NOLAN — AI-thread beat, 14s)

**⚠ At 14s this rides the ~15s single-generation ceiling with almost no margin, on a continuous
camera move — the highest-risk shot type for mid-take degradation. Build as 3 chained sub-shots
instead of one continuous render.**

**[START FRAME PROMPT — shared anchor]** A still: eight distinct saturated cyan threads suspended
independently in a deep black void, each clearly separated with generous negative space, camera
framed closer/tighter than the eventual wide shot, fine grain, crushed blacks, no crossing points
yet. Locks the starting positions/spacing of all eight department-threads.

**[Shot 22a — Threads Independent, ~4–5s]** Start frame: the anchor above. Slow pull-back begins;
threads drift and curve toward each other but do not cross yet. Ends on the first crossing point
about to form — capture that final frame as the start frame for 22b.

**[Shot 22b — Interlacing Begins, ~4–5s]** Start frame: last frame of 22a. Camera continues the same
pull-back rate and framing (match speed exactly so the 22a cut is invisible). Threads visibly weave
over-under-over, pattern forming across roughly half the frame. Ends mid-weave — that final frame
becomes the start frame for 22c.

**[Shot 22c — Pattern Completes, Wide, ~4s]** Start frame: last frame of 22b. Camera finishes the
pull-back to the wide, completed-pattern framing: eight threads now visibly weaving over-under-over
in a structured textile rhythm, gradually forming a pattern reminiscent of traditional Malaysian
woven cloth texture — geometric, repeating, deliberate, never a literal flag graphic. Full pattern
settles, crossing-point brightness stabilises.

Shared prompt language for all three sub-shots: 40mm-equivalent anamorphic, eight distinct cyan
threads (one per department function), each thread a clean even cyan line, brightness increasing
slightly at each weave-crossing point, cyan-active colour state throughout.

**[COMPILING NOTE]** Cut hard on action at each handoff (no dissolve) so the pull-back reads
continuous. Grade all three identically before cutting — no exposure/colour jump between them. If
camera-move consistency drifts across generations, spend the most re-render attempts on 22c — it's
the frame the audience settles on longest.

Model: Cinema Studio Video for all three sub-shots (continuous camera move + progressive weave).
Elements: none.

### Shots 24–25 — Entrance Build + Hold Loop (orig Shots 22–23) (NOLAN — AI-thread beat) — RESTRUCTURED

**Original two-shot design (fixed build → fixed-length loop) is fragile**: if the CDTO's actual walk
runs longer than the loop covers, the fixed shot either has to repeat with a visible seam or run
out before he reaches the stage. Adopting a better 3-part live-operated structure instead — this
directly solves the variable-length live-entrance problem rather than hoping a fixed clip's length
happens to match on the day.

**[START FRAME PROMPT — shared anchor]** A still: complete black void, one single faint cyan strand
visible near centre, static centred framing, no other strands present, minimal bloom, deep crushed
black. Locks the single-strand starting point.

**[Shot 24a — Ignition, ~3–4s, plays once]** Start frame: the anchor above. Static, centred, no
camera movement. A second strand appears, multiplication starts accelerating. Ends just as density
starts climbing quickly. Triggers automatically the instant the cue trigger fires (end of the final
VO line). Cyan brightening gradually and evenly, no single overwhelming flash, deep crushed blacks
held as long as possible.

**[Shot 24b — Loopable Build, ~5–8s per cycle, live-operated loop]** Start frame: last frame of 24a.
Strand count climbs toward a dense-but-not-final mid-density lattice, weaving toward the same
pattern-logic as Shot 22, brightness increasing evenly. **Critical**: grade and frame this sub-shot
so its LAST frame crossfades invisibly back into its own FIRST frame (matching strand density,
position, and brightness at both ends) — verify this match explicitly before approving. This is the
segment a live operator loops for as many cycles as the CDTO's actual walk requires.

**[Shot 24c — Final Lockup Resolve, ~3–4s, manually triggered]** Start frame: a mid-density frame
pulled from whichever 24b loop iteration is playing when the operator triggers "CDTO nears stage."
Strand count completes to the full dense lockup, resolving into the same songket pattern as Shot 22.
Must play cleanly in full regardless of which point in the 24b loop it interrupts.

**[COMPILING NOTE]** This beat needs a live operator with simple playback control at the event, not
just a fixed video file: 24a plays once at the cue trigger, 24b loops on a live switch, 24c is
manually triggered to break the loop and resolve as the CDTO nears the stage. A mismatched loop point
on 24b will read as a visible jump/flash live in the auditorium — this is worth a technical rehearsal
before the event (see Shot 26's live venue cue sheet).

Model: Cinema Studio Video for all three sub-shots. Elements: none.

### Shot 26 — Final Lockup & Venue Cue (orig Shot 24) (TEXT / AUDIO / LIVE-VENUE — no AI generation)

**This section was missing entirely — added to close the dangling reference in Shots 24–25's
compiling note ("see Shot 26's live venue cue sheet").** Not a generated shot: this is the run sheet
for the moment the video hands off to the live room.

**Trigger**: the instant Shot 24c (Final Lockup Resolve) completes and the final VO line finishes.

**Cue sequence**:
1. On-screen: threads resolve into the full lockup graphic — text cards BANYAK BENANG → SATU JALINAN
   → JALINAN MERDEKA (typeset in post, not AI-generated, matching the project's title-card font used
   in Shots 8/12/22).
2. Simultaneously, live venue: auditorium doors open, house lighting hits the entrance, CDTO walks in.
   This is a physical event, not video content — no AI generation, no video audio needed here.
3. On-screen text timed to his walk pace (not a fixed video duration): BERANI → BERSAMA → BERGERAK →
   MEMBINA MASA DEPAN, BERSAMA. A live operator advances these manually, watching his position.
4. As he nears the stage: final lockup tagline resolves — JALINAN MERDEKA — then SELAMAT HARI MERDEKA.
5. He steps on stage, house lights up, applause — live in the room, not video audio.

**Audio**: no VO, no music from this point on. Sound design only — the pulse-tone motif (§6) builds
to its fullest scale across Shots 24–25, timed to his walk, resolving to a calm held tone as he steps
on stage.

**Open items**: needs a technical rehearsal with the CDTO's actual walking pace before the event —
confirm whether the operator advances text cues via a simple manual trigger or a tracked/timed system.

---

## 5. Recommended Generation Order

1. **Reference Elements** (Section 2) — 3 elements, ~5–8 still generations total.
2. **Prologue background plates** (Section 3a) — 6 era stills.
3. **Keyframe stills** for all Live-Action + Network shots (draft 720p, Nano Banana Pro or Cinema
   Studio Image) — lock the look before spending on video.
4. **Prologue motion assembly** (3b) — highest complexity, do this once Reference Elements + plates
   are approved.
5. **Video generation**, batched by section (Cold Open → Jalinan → Merdeka → Kesejahteraan →
   Reveal → Entrance) so continuity issues surface early within a section rather than across the
   whole board.
6. **Composite overlay elements** (Shot 1 ignition, Shot 9 dissolve) — generate after their base
   shots are approved, since they must match final screen angles exactly.
7. **Upscale** only shots that survive review.

## 6. Audio Motif Consistency (project-wide throughline)

**Updated 2026-08-10 — native video audio is a real BGM risk, not just a prompt issue.** Seedance
2.0/Mini defaults `generate_audio: true`; Kling 3.0 defaults `sound: 'on'`. Both bundle whatever
audio the model invents — often including music — into one native track with no way to keep ambience
while excluding music from that same generation. A "no music" prompt negative alone does not
reliably override this: **the parameter itself must be set explicitly on every video call**
(`generate_audio: false` / `sound: 'off'`), not left to default. See §7.

**Ambience is always a separate, deliberate generation — never the video model's bundled audio.**
Nature sound, city ambience, and room tone are welcome throughout the film (e.g. Shot 1a's pre-dawn
skyline, Shot 1b/1c's quiet office, the Kesejahteraan vignettes' varied settings) but must come from
a dedicated `generate_audio` call with an explicit ambience-only prompt (e.g. "soft city ambience,
distant traffic hum, birdsong, no music, no melody, no rhythmic elements, no score") or a licensed
SFX library — never from letting a video model's native audio through unreviewed. This gives control
over exactly which ambience plays under each shot instead of accepting whatever the model bundled.

The pulse-tone motif is the film's sonic throughline across every AI beat — treat it as one
continuous idea scaling in intensity, not separate sound design per shot:
- **Shot 1 ignition**: small and uncertain — matches the dormant/flicker colour state.
- **Shot 4 (AI Moment)**: distinct and textured, reflecting the mesh restructuring.
- **Shot 9 dissolve**: clean and satisfying — resolution, not distress.
- **Shot 22 (Reveal weave)**: drops to near-silence.
- **Shots 24–25 (Entrance)**: builds to its fullest scale, timed to the CDTO's walk.
- **No music or score at any point in the entire film, including the entrance** — ambience and the
  pulse-tone motif only. This applies project-wide, not shot-by-shot.
- Live-action ambient sound should be recorded/mixed under the AI beats' sound design as one
  continuous soundscape, not swapped out where the two meet.

## 7. Before Any Batch

- `models_explore` to confirm current model IDs/params — do not assume `cinematic_studio_3_0` etc.
  are still named that.
- **Set native audio off explicitly on every video generation call** — `generate_audio: false`
  (Seedance 2.0/Mini) or `sound: 'off'` (Kling 3.0) — do not rely on prompt negatives alone; this is
  a parameter, not a prompt instruction, and defaults to *on* for both models (§6).
- `get_cost: true` on every batch, report total credits, wait for go-ahead.
- Aspect ratio `16:9` explicit on every call.
- Drafts at 720p first; only upscale approved survivors.
- Lock a single project frame rate before any generation or shoot begins — mixed frame rates
  produce conversion artifacts at cut points that are painful to fix in the edit.
- **Updated 2026-08-10**: with NOLAN unified project-wide (§1), there's no longer a live-action/
  NETWORK seam to reconcile — one continuous grading pass across the whole film, with the cyan accent
  exception (§1.1) applied only to AI-thread shots within that single pass.
