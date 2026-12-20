# CadenceLock (Lite)

A keystroke-rhythm authenticator in vanilla HTML, CSS and JavaScript. It checks what you type and the timing between your keystrokes.

**Live site:** _add your deployed URL here_

## Screenshots
_Add screenshots or a screen recording here (for example `docs/demo.gif`)._

## How it works
1. **Enroll:** type the passphrase 3 times. The inter-key gaps (from `performance.now()`) are averaged per position and saved in `localStorage`.
2. **Unlock:** type the passphrase again. The text must match exactly, then the rhythm is scored.
3. **Cadence bars:** outlined bars are the expected gaps, filled bars are your actual gaps (green within tolerance, red outside).

### Similarity algorithm (`score()`)
- Per gap: `similarity = max(0, 1 - |actual - expected| / expected)`
- Overall: mean of all gap similarities x 100
- Pass if overall >= `100 - tolerance` (slider: 5% to 60%)
- Normalized mode: actual gaps are first scaled by `sum(expected) / sum(actual)`, so overall speed is ignored.

### Input hygiene
- `event.repeat` is ignored; paste, copy, cut, drop and right-click are blocked.
- Arrow keys, Home, End and Delete are blocked so the caret stays at the end.
- Backspace and clearing are handled in `makeCapture()`.

## Questions
**Q1: 5 letters, 2 Backspaces, then Shift + a letter?**
In `makeCapture()`, the `keydown` handler only records a timestamp when `e.key.length === 1`, so Shift and Backspace never add one. The `input` handler then pops timestamps until `cap.times.length === input.value.length`, which keeps the array aligned with the text. Emptying the field leaves an empty array.

**Q2: saved gap 200 ms, typed 300 ms?**
In `score()`, error = |300 - 200| / 200 = 0.5, so that gap scores 0.5 (50%). The slider does not change the score. It changes the pass threshold (`100 - tolerance`) and whether a gap's bar is green or red (error <= tolerance).

## Run locally
Open `index.html` in a browser. No build step.
