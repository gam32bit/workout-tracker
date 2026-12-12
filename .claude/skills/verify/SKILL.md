---
name: verify
description: How to run and drive this app to verify changes end-to-end in a headless browser.
---

# Verifying workout-tracker changes

Single-file vanilla-JS PWA (`index.html`), no build step, data in IndexedDB.

## Launch

```bash
python3 -m http.server 8123 &   # any static server works
```

Drive with Playwright (`chromium` at `/opt/pw-browsers/chromium` on remote runners; `npm install playwright` in a scratch dir, no browser download needed).

## Gotchas

- **A fresh browser profile has an empty DB.** Seed history by clicking the
  **"Load sample data"** button on the empty home screen — `SEED` in
  `index.html` is NOT loaded automatically. Use
  `getByRole('button', { name: 'Load sample data' })` — `text=Load sample
  data` also matches the empty-state paragraph and silently clicks that. Latest seeded Bench Press:
  47.5 kg × [8,8,7]/[8,8,8].
- Flow to the logging screen: **Log a workout → pick "Push + Legs" → Start**.
  Weighted exercises require confirming weight (input prefills from last
  session) before the reps stepper appears.
- Reps are entered via a stepper (`+5` / `+` buttons), then **"Log set N"**.
- Logging or skipping the 3rd set auto-advances to the next exercise (or to
  Review after the last one); there is no "Next exercise" button. To reach
  Review quickly, loop: Confirm weight → Skip set ×3.
- Set deltas sit to the right of the set value: reps/time for unweighted
  (`+1`, `+5s`), est. 1RM for weighted (`+6` over a tiny `1RM` label). No
  volume line. A tie shows `same as last` / `same ×N` (sessions running,
  today included) on its own line instead of `=`.
- Logged set boxes on the logging board are buttons (`Set 1: 13. Tap to
  redo`); tapping one enters redo mode (eyebrow "Redo set N", **Save set N**
  / **Cancel**, Undo hidden).
- Timed sets have no inline text field: `#set-time-button` opens a sheet
  with a `role=spinbutton` scroll-snap wheel (44px rows, 5s steps, swipe up
  = more; ArrowUp/Down ±5s; `aria-valuenow` = seconds). The wheel includes an
  off-grid current value (e.g. a 2s stopwatch time) so opening it never
  rounds. "Type a time instead" in the sheet shows `#set-time-input`. Done
  is `getByRole('button', { name: 'Done', exact: true })`.
- Log set never no-ops silently: 0 reps or an unreadable time shows a
  `[role=status]` error under the input.
- The workout date defaults to the session's `startedAt` (stored in the
  `inProgressWorkout` localStorage snapshot), not the day you finish.
- On the Review screen, skipped-set boxes are `<button>`s labeled
  "SKIP Set n" — use `exact: true` when locating the "Skip set" action
  button or Playwright strict mode trips.
- Home shows "All notes (N)" when any workout has a note (sample data has one).
- Logging shows one row of set boxes: unlogged boxes show last session's
  value, logged ones flip to this session's value + delta (`.set-box-done`,
  `.set-box-skip`). `h1` holds the exercise name.
- The exercise list during logging is a bottom sheet opened from the "Up
  next" row — its accessible name contains "Open exercise list".
- Screenshot after ~450ms: screens fade in, so an immediate capture is dimmed.
- Workout types are archived or deleted via swipe-left or **Edit** on Select
  workout (buttons "Archive <name>" — no confirm — and "Delete <name>",
  behind a `confirm()`). Deletes are `hidden: true` tombstones, archives are
  `archived: true` records, in the `workoutTypes` store. "Archived workouts
  (N)" under "+ New workout" opens a sheet with "Unarchive <name>" /
  "Delete <name>". Creating a workout with an archived name offers to
  unarchive it.
- The weight field accepts a trailing unit ("45 lbs", "20kg") and shows an
  inline error (`[role=status]`) instead of silently ignoring bad input.
- Single-side (`bilateral`) non-timed exercises show an **Uneven sides**
  toggle under the stepper; it swaps in Left/Right steppers (buttons labeled
  "Left reps plus 1" etc.). Splits are stored as `sides: [{l, r} | null]`
  parallel to `sets` (which keeps the total). Split Squats in Push + Legs is
  a convenient one to test. Review accepts "8/7" when editing such a set.
