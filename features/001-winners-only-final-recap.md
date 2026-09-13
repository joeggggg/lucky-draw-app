# Feature 001: Winners-Only Final Recap

**Status:** Shipped
**PRP version at drafting:** 1.0.0
**Target PRP version:** 1.1.0

## Problem / Goal

The Final Results screen originally listed every checked-in participant (e.g. all 500 in the
stub dataset), which is wrong for a screen shown to the whole room at the end of the show — it
buries the 15 people who actually won inside a long roster nobody on stage wants scrolled
through live. The full roster is still needed, just not as the on-screen recap.

## User Story

As the host/MC, I want the final on-screen recap to show only the winners (grouped by round),
so that the closing moment of the show is a clean celebration, not a data dump.

## Acceptance Criteria (Given/When/Then)

1. Given the last round has just been completed, when the host clicks "View Final Summary",
   then the Final Results screen shows only participants with a claimed prize, grouped under
   their round's heading (5th → 1st, in draw order).
2. Given a round had 0 winners (should not normally happen, but e.g. pool was exhausted), when
   viewing Final Results, then that round's heading is simply omitted (no empty section shown).
3. Given the Final Results screen is showing winners only, when the host clicks
   "Export Full Roster (CSV)", then the downloaded file still contains **all** original
   participants (winners and non-winners), with `claimedPrize` and `finalStatus` columns —
   the on-screen filtering does not affect the export.

## UI / API Details

- `renderFinal()` iterates `state.rounds` / `state.roundWinners[idx]` (already tracked per
  round during the draw) instead of `state.participants` — no new state needed.
- Reuses the existing `.winner-list` / `.final-round-block` styling already used by the
  per-round recap screens, for visual consistency.
- Added a one-line hint under the winner list clarifying the export contains the full roster,
  so the host isn't confused by the mismatch between what's on screen and what's in the file.
- Export button renamed from "Export Results (CSV)" to "Export Full Roster (CSV)" to make that
  distinction explicit.

## Edge Cases

- Zero prizes claimed all event (e.g. everyone eliminated / pool exhausted every round): show
  "No prizes were claimed this event." instead of an empty screen.

## Non-Functional Notes

No new dependencies. No change to the CSV export schema (§9 of the PRP).

## Out of Scope

- Any change to what the CSV export contains — that's intentionally still the full roster.
- Sorting/filtering controls on the final screen — fixed round order is sufficient for a live
  show.
