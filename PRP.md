# PRP — Lucky Draw App

**Version:** 1.3.2
**Status:** Active development — live for stakeholder review
**Last updated:** 30-Dec-2026

> Product Requirements Prompt for a single-file, offline, host-controlled lucky draw web app
> for a company year-end party. This is the source of truth before implementation
> starts — any change in scope updates this file first.
>
> **Versioning**: this PRP is versioned (semver-ish: MAJOR.MINOR.PATCH). Bump MINOR for a new
> feature, PATCH for a clarification/correction, MAJOR for a scope-changing rewrite. Every
> feature that lands gets an entry in the Changelog (§0) and a corresponding spec file in
> [`features/`](features/) — see §13 for the process. Git history is the diff-level record;
> this changelog is the human-readable summary.

## 0. Changelog

| Version | Date | Change | Feature spec |
|---|---|---|---|
| 1.0.0 | 11-Sep-2026 | Initial PRP: 5-round tiered draw, per-round strike/elimination, no-repeat winners, CSV import/export, single-file offline app | — |
| 1.1.0 | 11-Sep-2026 | Final Results screen shows winners only (grouped by round), not the full roster | [features/001-winners-only-final-recap.md](features/001-winners-only-final-recap.md) |
| 1.1.0 | 11-Sep-2026 | Added configurable rolling/winner sound effects (Web Audio API, no bundled files) | [features/002-rolling-sound-effects.md](features/002-rolling-sound-effects.md) |
| 1.2.0 | 13-Sep-2026 | Default prize catalogue (real names + photos) and preloaded 500-row demo participant list, for hosting the app for customer/stakeholder review | [features/003-default-prize-catalogue-and-demo-data.md](features/003-default-prize-catalogue-and-demo-data.md) |
| 1.2.1 | 13-Sep-2026 | Pushed to GitHub (`joeggggg/lucky-draw-app`) and deployed via GitHub Pages; recorded live review URL in §12 | — |
| 1.3.0 | 30-Dec-2026 | Roll animation locks the staff ID one place at a time, left to right; default roll duration 2.5s → 3s; Undo hidden mid-roll | [features/004-place-by-place-digit-reveal.md](features/004-place-by-place-digit-reveal.md) |
| 1.3.0 | 30-Dec-2026 | Sidebar listing claimed prizes and winners' names throughout the show | [features/005-claimed-prizes-sidebar.md](features/005-claimed-prizes-sidebar.md) |
| 1.3.1 | 30-Dec-2026 | Fixes: a round with 0 slots no longer draws a winner; an invalid CSV no longer clears the loaded participant list | — |
| 1.3.2 | 30-Dec-2026 | Neutral rebrand: new party eagle logo and browser icon, company name and logos removed | — |

## 1. Goal & Why

**Goal**: give the event host/MC a big-screen tool to run a 5-round, tiered-prize lucky draw
for checked-in staff, with reveal animation, full manual control over pacing, and a clean
export for prize-collection follow-up.

**Why**: the previous approach (manual/Excel-based draws or generic raffle tools) can't handle
this event's specific rules — partial attendance (85 of 100 invited), staff leaving before the
draw ends, no-repeat-winner constraints, and tiered elimination logic. A generic Kahoot-style
tool also over-engineers this (no phone/QR broadcast is wanted — audience only watches the
shared screen).

## 2. Actors

| Actor | Role |
|---|---|
| **Host / MC** | Sole operator. Drives every action (roll, confirm, re-roll, navigate). No audience input device. |
| **Audience (checked-in staff)** | Passive viewers of the shared/projected screen. No app interaction. |
| **P&C team (post-event)** | Consumes the exported result file to follow up on unclaimed/claimed prizes. |

## 3. Scope

### In scope
- Single self-contained `index.html` (no build step, no server, no install) — opens directly
  in a browser, presented fullscreen on the venue projector/big screen.
- CSV import of checked-in participants (`staffId, fullName, department`).
- 5 configurable prize rounds (default: 5th→5 slots, 4th→4, 3rd→3, 2nd→2, 1st→1), each with a
  name and prize image, editable without touching app logic. Ships pre-populated with the real
  default prize catalogue and photos (see [features/003](features/003-default-prize-catalogue-and-demo-data.md)).
- Ships with a preloaded 500-row demo participant list (clearly marked as demo data) so the app
  is immediately explorable when hosted for review — a real CSV upload fully replaces it.
- One-at-a-time roll animation per slot: every place of the staff ID spins, then locks left to
  right (thousands → hundreds → tens → ones).
- Sidebar of claimed prizes with winners' names, visible throughout the show.
- Host controls: Roll → Confirm Claimed / Re-roll (Absent) → Next Round → Previous Round
  (read-only recap) → Undo last action (mis-click safety valve) → Reset / New Event.
- No-show elimination rule (§5).
- No-repeat-winner rule: once claimed, a `staffId` is removed from every future round's pool.
- CSV/Excel export of the full original roster + a `claimedPrize` column for P&C.
- Neutral branding: red/white theme, party eagle logo in `assets/`, swappable background.

### Out of scope
- Any network/live-sync feature (no QR code, no per-phone participation, no multi-device sync).
- Persistent backend/database — state lives in the browser session; export is the durable record.
- User authentication/login — the host is trusted to control the single instance.
- Automated prize-slot count changes mid-round (round config is locked once a round starts).

## 4. Confirmed decisions (from discovery Q&A)

1. **Strike/elimination scope**: no-show strikes are tracked **per round only** (do not carry
   over between rounds). A `staffId` that no-shows **twice within the same round** is
   permanently eliminated from **all remaining rounds** (not just the current one).
2. **Reveal granularity**: winners are revealed **one slot at a time**, even within a
   multi-slot round (e.g. 5th prize's 5 winners are drawn and confirmed individually).
3. **Delivery format**: a **single self-contained HTML file** (portable — e.g. USB stick,
   no install), not a hosted app or build pipeline.
4. **No VIP/organizer exclusion list** — the only exclusion mechanism is the no-show rule.
5. **Winners never claim twice** — claimed staff are removed from all subsequent round pools.

## 5. Draw rules — state machine

**Pool for round N** = all participants where `status = active` AND `claimedPrize = none` AND
not eliminated.

Per slot within a round:
1. Host clicks **Roll** → animation plays → one random `staffId` drawn from the current round's
   live pool → staffId locks place by place, left to right → reveal name + department.
2. Host clicks one of:
   - **Confirm Claimed** → `claimedPrize = <round name>`, `status = claimed`, removed from the
     pool for all remaining rounds → advance to next slot.
   - **Re-roll (Absent)** → increment this `staffId`'s **this-round** strike counter.
     - Strike = 1 → return to this round's pool (may be redrawn later in the same round).
     - Strike = 2 → `status = eliminated` (excluded from this round and every subsequent
       round) → draw next candidate for the same slot.
3. Round is complete when all its slots are filled with confirmed winners. A round with 0 slots
   goes straight to its (empty) recap.
4. Host may go **Next Round** (locks this round's results) or **Previous Round** (view-only
   recap — no re-draw, no state change) at any time after at least one full round is done.
5. **Undo last action** reverses only the single most recent Confirm/Re-roll/Elimination event
   (one level of undo, not a full history stack) — mitigates host mis-clicks on a live mic.

## 6. Data model

**Participant record** (loaded from CSV, held in memory, written back on export):

| Field | Source | Notes |
|---|---|---|
| `staffId` | CSV | Unique key |
| `fullName` | CSV | Display name |
| `department` | CSV | Display + export |
| `status` | derived | `active` \| `eliminated` \| `claimed` |
| `claimedPrize` | derived | Round name, blank if none |
| `roundStrikes` | derived, transient | Resets to 0 at the start of each round |

**Round config**:

| Field | Notes |
|---|---|
| `roundId` | 5th, 4th, 3rd, 2nd, 1st (order fixed; count configurable) |
| `prizeName` | e.g. "iPhone Duo" |
| `prizeImage` | shown before rolling starts, as the "up next" card |
| `slots` | integer, host-editable in config |

**App config** (single JSON block, host-editable, no code changes needed):
brand colors (red/white), logo/background asset paths, per-round prize list, animation
timing/style, sound effect toggle + volume.

## 7. UI / screen flow

1. **Setup screen**: upload CSV → validate columns → show participant count → load round
   config (defaults pre-filled, editable) → "Start Show".
2. **Round intro**: shows prize name + image + slot count for the upcoming round ("5th Prize —
   5 winners").
3. **Draw screen**: big rolling number display, one cell per place of the staff ID, with a
   synchronized rolling sound effect (host-configurable on/off + volume) → places lock left to
   right → name + department appear with a reveal sting once the last place locks → Confirm / Re-roll buttons appear → running tally of slots filled this round.
4. **Round recap**: list of this round's confirmed winners before advancing.
5. **Previous-round recap** (via Back nav): same layout, read-only, no action buttons.
6. **Final summary** (after the last round completes): **winners only**, grouped by round —
   not the full participant list. The full roster (including non-winners) is still available
   via the **Export CSV** button, for P&C follow-up (§9).

Screens 2–5 also show the **claimed prizes sidebar**: winners' names and staff IDs grouped by
prize, newest first, updated the moment a claim is confirmed or undone.

## 8. Non-functional requirements

- Runs fully offline after the CSV is loaded (no CDN dependency required at runtime — any
  library used must be vendored/inlined into the single file). Sound effects are synthesized
  with the Web Audio API (oscillator tones), not audio files, to keep the file self-contained.
- Fullscreen-friendly, high-contrast red/white theme readable from the back of a room.
- Animation must be snappy enough not to stall the show (target ≤2–3s per roll, host-configurable).
- No data leaves the browser — participant data is sensitive HR information.
- Must tolerate a mid-show browser refresh gracefully being **out of scope** for v1 (no
  localStorage persistence required) — a refresh loses in-memory state; call this out to the
  host as an operational caveat (don't refresh the tab mid-show).

## 9. Export format

CSV/Excel download containing the original CSV columns (`staffId, fullName, department`) plus:
- `claimedPrize` (blank if none)
- `finalStatus` (`claimed` / `eliminated` / `active-unclaimed`)

## 10. Risks & open questions

| # | Item | Default assumption | Needs confirmation? |
|---|---|---|---|
| 1 | Mid-show refresh loses all state | Documented as operational caveat, no persistence built | No — accepted for v1 |
| 2 | Duplicate `staffId` rows in CSV | Reject/flag at import time | No — sane default |
| 3 | Round with 0 eligible remaining participants (pool exhausted by eliminations) | Show a host-visible warning; host decides to reduce slots or proceed | Confirm if it happens live |
| 4 | Reusability for future years | Reset/New Event control clears state + allows fresh CSV upload, same file reused | No — accepted for v1 |

## 11. Acceptance criteria (Definition of Done)

- [ ] CSV of 85 participants loads and validates.
- [ ] All 5 rounds run end-to-end with correct slot counts, fully configurable via the config block.
- [ ] A `staffId` drawn twice with two "Absent" clicks in the *same* round is excluded from all later rounds.
- [ ] A `staffId` drawn once with one "Absent" click in a round can still be redrawn later in that same round.
- [ ] A confirmed winner never appears in any later round's pool.
- [ ] Host can navigate back to any completed round and see its winners without altering state.
- [ ] Undo reverses exactly the last action.
- [ ] Export produces a CSV with all participants plus `claimedPrize` and `finalStatus`.
- [ ] App opens and runs from a double-clicked local HTML file with no server and no internet.
- [ ] Party eagle logo renders correctly from `assets/`.

## 12. File locations

- Canonical dev copy (code + specs, git-tracked): `E:\local\lucky-draw-app\`
  - Code: `index.html` (single file).
  - Brand/prize assets: `assets\` (party eagle logo + prize images).
  - This PRP: `PRP.md`.
  - Feature specs: `features\` (see §13).
  - Test fixture: `stub-participants-500.csv`.
- Docs archive / historical reference (Drive-synced, not actively edited): `G:\My Drive\tiengiap\initiatives\lucky-draw-app\`.
- Git remote: [github.com/joeggggg/lucky-draw-app](https://github.com/joeggggg/lucky-draw-app) (`main` branch).
- **Live review URL (GitHub Pages, deployed from `main` root):** https://joeggggg.github.io/lucky-draw-app/

## 13. Feature process (going forward)

Every new feature or enhancement — no exceptions — gets drafted **before** implementation as a
file in [`features/`](features/), using [`features/_TEMPLATE.md`](features/_TEMPLATE.md):
problem/goal, user story, Given/When/Then acceptance criteria, UI/API details, edge cases,
out-of-scope. Naming: `NNN-kebab-slug.md`, numbered sequentially in the order drafted.

Workflow:
1. Draft the feature file (`status: Draft`) — this is the spec to review/agree before coding.
2. Build against its acceptance criteria.
3. Flip `status` to `Shipped`, bump this PRP's version (§0 Changelog) with a link to the feature
   file, and update whichever numbered section above the feature actually changed (scope, data
   model, screen flow, NFR, etc.) so the PRP always describes current-state truth.

Shipped features:

| # | Feature | Status |
|---|---|---|
| 001 | [Winners-only final recap](features/001-winners-only-final-recap.md) | Shipped (v1.1.0) |
| 002 | [Rolling/winner sound effects](features/002-rolling-sound-effects.md) | Shipped (v1.1.0) |
| 003 | [Default prize catalogue & demo data](features/003-default-prize-catalogue-and-demo-data.md) | Shipped (v1.2.0) |
| 004 | [Place-by-place digit reveal](features/004-place-by-place-digit-reveal.md) | Shipped (v1.3.0) |
| 005 | [Claimed prizes sidebar](features/005-claimed-prizes-sidebar.md) | Shipped (v1.3.0) |
