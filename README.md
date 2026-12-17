# Triage Rush — Waiting Room Arcade

A tiny one-file browser game you can play in the waiting room. You're running triage: patients pop up as colored faces with a timer ring, and you tap them before their ring runs out.

| Patient | Points | Fuse |
|---|---|---|
| 🔴 Critical | 5 | shortest |
| 🟠 Urgent | 3 | medium |
| 🟢 Stable | 1 | longest |

- 3 hearts. A patient who times out costs a heart and resets your combo.
- Every 4 consecutive taps bumps your multiplier (up to x6).
- Difficulty ramps up over 45 seconds. Best score is saved in `localStorage`.
- Works with mouse on desktop and touch on phone; `P` / `Esc` pauses.

## Play

Open `index.html` in any browser — no build step, no dependencies.

## Files

- `index.html` — the entire game (HTML + CSS + JS + canvas, ~23 KB)
