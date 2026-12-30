# Feature 004: Place-by-Place Digit Reveal

**Status:** Shipped
**PRP version at drafting:** 1.2.1
**Target PRP version:** 1.3.0

## Problem / Goal

The roll animation scrambled the whole staff ID and then swapped in the winner all at once, so
the suspense ended in a single frame. Settling the number one place at a time, left to right
(… thousands → hundreds → tens → ones), lets the room follow along and check their own ID
digit by digit until the last one lands.

## User Story

As the audience, I want the winning number to lock in one digit at a time from left to right,
so that I can see whether I'm still in the running right up to the final digit.

## Acceptance Criteria (Given/When/Then)

1. Given the host clicks Roll, when the animation starts, then every place of the staff ID spins
   in its own cell.
2. Given the reels are spinning, when time passes, then places lock strictly left to right; a
   locked place shows the winner's real character and never changes again, while every place to
   its right keeps spinning.
3. Given the last (ones) place locks, then the winner's name and department appear, along with
   the Confirm / Re-roll buttons. They are never shown earlier.
4. Given the host sets "Duration per roll" on the setup screen, then the last place locks at
   that duration, whatever the ID length.
5. Given sound is enabled, when a place locks, then a short "lock" sound plays on top of the
   existing rolling ticks; the reveal sting still plays at the end.

## UI / API Details

- The winner is still picked up front with an even chance over the active pool (`rollSlot()`).
  The animation only reveals that pick, so the odds are unchanged.
- `reelLockTimes(n, duration)` sets the schedule. Gaps widen towards the last place, so the
  ones digit gets the longest wait.
- `CONFIG.animation.rollDurationMs` default goes from 2500 to 3000 to give each place room
  (still inside the PRP §8 target of ≤2–3s). No other config change.
- Timing follows the clock rather than a tick count, so a slow laptop still finishes on time.
- The number of cells is the longest `staffId` in the imported list, and cell size scales down
  for long IDs.

## Edge Cases

- **Mixed ID lengths**: shorter IDs are aligned to the right so places line up; the unused
  leading cells lock as dimmed blanks. No zero is added, because `42` and `0042` may be
  different IDs.
- **Letters / separators** (e.g. `NV-0123`): each cell spins only through the kind of character
  found at that place in the imported list, so a shared prefix simply stands still.
- **Undo during a roll**: the Undo button is hidden while the reels spin. Previously it could be
  clicked mid-roll, and the running roll then overwrote the restored state.
- **Reduced motion**: with the OS "reduce motion" setting on, the flip/flicker effect is off;
  digits still change and lock in order.

## Non-Functional Notes

No dependency, no asset, still one offline file.

## Out of Scope

- Host-paced locking (one click per digit).
- Showing how many staff still match the digits locked so far.
- Separate timing per place on the setup screen.
