# Feature 005: Claimed Prizes Sidebar

**Status:** Shipped
**PRP version at drafting:** 1.2.1
**Target PRP version:** 1.3.0

## Problem / Goal

During the show, earlier winners were only visible by leaving the draw screen for the
previous-rounds recap. The room should be able to see who has won what at any moment.

## User Story

As the host/MC and the audience, I want a sidebar listing every claimed prize with the winner's
name, so that winners stay recognised on screen for the whole show.

## Acceptance Criteria (Given/When/Then)

1. Given the show has started, when any round intro, draw or recap screen is showing, then the
   sidebar is visible beside it with the total number of prizes claimed.
2. Given the host clicks "Confirm Claimed", then the winner's name and staff ID appear in the
   sidebar immediately, at the top and highlighted while the winner celebration is showing.
3. Given a candidate has only been revealed, or was marked absent, then they are not listed.
4. Given winners in several rounds, then they are grouped by prize (label, description, photo,
   claimed / total slots), most recent round first.
5. Given the host clicks Undo after a confirm, then that winner disappears from the sidebar.
6. Given more winners than fit on screen, then the sidebar scrolls by itself and the page does
   not grow.

## UI / API Details

- `renderClaimedSidebar()` reads `state.rounds` / `state.roundWinners`; no new state, so undo and
  reset work without extra code.
- Staff ID is shown next to the name because full names can repeat across departments.
- Replaces the "Confirmed so far" line on the draw screen, which listed the same names.
- Not shown on the setup screen (nothing claimed) or Final Results (already the full winner
  list).

## Edge Cases

- No winners yet: shows "No prizes claimed yet."
- Rounds with no winners are left out.
- Narrow screens (≤900px): the sidebar moves below the main content.

## Non-Functional Notes

Names, IDs and labels go through `escapeHtml()` like everywhere else. Works offline.

## Out of Scope

- A hide/show toggle, and editing or removing winners from the sidebar.
- Any change to the CSV export.
