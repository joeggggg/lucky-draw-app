# Feature 002: Rolling & Winner Sound Effects

**Status:** Shipped
**PRP version at drafting:** 1.0.0
**Target PRP version:** 1.1.0

## Problem / Goal

The roll animation was visual-only. For a live year-end-party stage moment, silence during the
number-glitch undercuts the suspense the animation is trying to build. Sound needs to be
addable without breaking the single-file/offline constraint (no bundled audio files, no CDN).

## User Story

As the host/MC, I want the rolling animation (and the winner reveal) to have sound effects, and
I want to be able to turn them off or adjust volume, so that the draw feels more like a live
game show and still works in venues with their own PA setup or where sound isn't wanted.

## Acceptance Criteria (Given/When/Then)

1. Given sound is enabled (default), when the host clicks Roll, then a tick sound plays in sync
   with each digit change of the glitch animation, and a short "reveal" sting plays the moment
   the candidate settles.
2. Given sound is enabled, when the host clicks "Confirm Claimed", then a short triumphant
   chime plays during the winner celebration pause.
3. Given sound is enabled, when the host clicks "Re-roll (Absent)", then a short low buzz
   plays.
4. Given the host unchecks "Enable rolling & winner sound effects" on the setup screen, when
   any of the above events occur, then no sound plays at all.
5. Given the host adjusts the volume slider, when a sound next plays, then it plays at the
   updated volume (0–100%).
6. Given the host clicks "Test Sound" on the setup screen, then the winner chime plays
   immediately, so they can check audio routing before starting the show.
7. Given a browser/environment where the Web Audio API is unavailable, when any sound-triggering
   event occurs, then the app continues to function normally with no sound and no thrown error.

## UI / API Details

- New `CONFIG.sound = { enabled: true, volume: 0.6 }`, editable via a new "4. Sound Effects"
  card on the setup screen (checkbox + range slider + Test Sound button).
- All sounds are synthesized at runtime with the Web Audio API (`OscillatorNode` + `GainNode`
  envelopes) — no audio files bundled, keeping the app a single self-contained HTML file.
- `AudioContext` is created/resumed synchronously inside the `Roll` button's click handler
  (`rollSlot()`), to satisfy browser autoplay-gesture policies.

## Edge Cases

- Autoplay policy: context creation happens inside a real click handler, not on page load, so
  it isn't blocked.
- Web Audio unsupported: `ensureAudioCtx()` returns `null` and every `playTone()` call becomes a
  no-op — verified no console errors in that path.

## Non-Functional Notes

Zero added file size beyond a small amount of JS (no audio assets). Fully offline-compatible —
satisfies the existing "no CDN, no bundled binary assets" NFR (PRP §8).

## Out of Scope

- Per-sound volume/mute (only a single master enable + volume).
- Background music/ambience during setup or between rounds.
- Uploadable custom sound files — synthesized tones only, for v1.
