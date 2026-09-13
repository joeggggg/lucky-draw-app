# Feature 003: Default Prize Catalogue & Preloaded Demo Data

**Status:** Shipped
**PRP version at drafting:** 1.1.0
**Target PRP version:** 1.2.0

## Problem / Goal

The app is about to be hosted for a customer/stakeholder review — someone opening it cold needs
to see the real draw experience immediately (actual prize names/photos, a populated
participant list), without first hunting down a CSV to upload or typing in prize names by hand.
Today the setup screen starts fully empty (generic "5th Prize" placeholders, no image, no
participants, "Start Show" disabled) — fine for a real event host who brings their own data,
wrong for a reviewer who just wants to see it work.

## User Story

As a reviewer/stakeholder opening the hosted app for the first time, I want the 5 real prizes
(with photos) and a full sample participant list already loaded, so that I can immediately click
"Start Show" and experience the actual draw flow without any setup steps.

As the event host, I still want to be able to upload the real event-day CSV and it should
completely replace the demo list, with no leftover demo participants mixed in.

## Acceptance Criteria (Given/When/Then)

1. Given the app is opened fresh (no prior CSV upload this session), then the 5 round rows are
   pre-filled with: 5th = Apple AirPods Pro, 4th = Apple iPad Mini, 3rd = Samsung QLED 4K 65"
   Smart TV, 2nd = Samsung 2-Door Fridge Inverter 448L, 1st = Apple iPhone 18 Pro Max — each
   with its prize photo already attached (from `assets/`), not just a text description.
2. Given the app is opened fresh, then the participant list is already loaded from
   `stub-participants-500.csv` (500 rows) and the setup screen shows a **visibly marked demo
   banner** (e.g. "Demo data — replace with the real event-day CSV before the show"), so nobody
   mistakes sample names for real staff.
3. Given demo data is loaded, when the host uploads a real CSV via the existing file input, then
   the demo participants are fully replaced (not merged/appended) and the demo banner disappears.
4. Given demo data is loaded, then "Start Show" is enabled immediately (no upload required) —
   consistent with the existing rule that Start Show just needs `participants.length > 0`.
5. Given the host edits a round's prize description/image on the setup screen, then that edit
   overrides the default for that session, same as it already works for any other round field.

## UI / API Details

- `DEFAULT_ROUNDS` gets real `desc` and `prizeImage` (relative path into `assets/`) values
  instead of empty strings.
- New `DEFAULT_PARTICIPANTS_CSV` constant: the raw text of `stub-participants-500.csv`,
  embedded directly in `index.html` (not fetched at runtime) — fetch() against a `file://` page
  is blocked by browser CORS rules, so embedding is the only approach that works both when
  double-clicked locally and when hosted on a real web server.
- New `state.isDemoData` flag: `true` on initial load (parsed from the embedded default CSV via
  the existing `parseCSV`/column-detection pipeline — no duplicated parsing logic), flipped to
  `false` the moment `handleCSVFile` successfully loads a real file.
- Setup screen shows a `.warning`-styled banner instead of the plain `.success` message
  whenever `state.isDemoData` is true; reverts to the normal "✅ N participants loaded" message
  once real data is uploaded.

## Edge Cases

- Reviewer uploads a CSV that fails validation (bad columns) after demo data was loaded: demo
  data and `isDemoData: true` are left untouched (matches existing `handleCSVFile` error
  handling, which only replaces `state.participants` on success).
- "Start New Event" (reset) after a real event: resets to the **demo** dataset again, not an
  empty state — acceptable since the host explicitly uploads their own CSV before every real
  show; the alternative (resetting to empty) would regress the reviewer experience.

## Non-Functional Notes

Embedding ~22KB of CSV text adds a small, fixed amount to `index.html`'s size — no runtime
performance impact (same in-memory parse path as a manual upload). No new dependency, no
network call, no CDN — stays fully offline-compatible.

## Out of Scope

- Any change to the real event workflow — this only affects what's preloaded before a host or
  reviewer does anything.
- Persisting host edits to the round catalogue across a page refresh (still explicitly
  out-of-scope per the PRP's existing no-persistence NFR).
