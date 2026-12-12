# Progressive Overload

A lightweight, mobile-first PWA for tracking gym workouts and monitoring progressive overload over time.

## Features

- **Log workouts** — Select a workout type, customize your exercise list, and log sets/reps/weight as you go
- **Progressive overload tracking** — See how each set compares to your last session, with the change beside each number (est. 1RM for weighted lifts) and a "same ×N" streak when you've matched it; kg and lbs sessions are compared on a normalized scale
- **Crash-safe sessions** — In-progress workouts are saved continuously; if the app is killed mid-session you can resume right where you left off
- **Progress charts** — Visualize trends for any exercise over time with per-exercise history graphs
- **Workout history** — Browse all past sessions; view full details for any workout, or delete one
- **Past workout logging** — Optionally backfill sessions with a custom date
- **Workout templates** — Built-in templates for Push + Legs, Pull + Core, and Full Body; templates auto-update based on your last session for that type. Swipe left (or tap Edit) to archive or delete a workout type. Archived types drop off the list until you unarchive them from **Archived workouts** at the bottom of the screen; either way, past sessions stay in your history
- **Exercise types** — Supports weighted (lbs/kg), reps-only, and timed exercises
- **Time dial** — Tap a timed set's time to open a scroll wheel in 5-second steps (swipe up for more); a stopwatch and a "Type a time" option cover odd or long durations
- **Uneven sides** — Single-side exercises (lunges, split squats) can log left and right reps separately; the total still drives deltas and charts
- **Flexible sets** — Three sets per exercise by default, with extra sets available on demand
- **Undo last set** — Remove the most recently logged set while mid-session
- **Redo any set** — Tap a logged set on the board to re-enter it (or fill in one you skipped) without undoing the sets after it
- **Backup & restore** — Export workouts and your exercise library to a JSON file; imports validate records and skip duplicates
- **Works offline** — Service worker caches the app for full offline use
- **No account required** — All data is stored locally in IndexedDB; nothing leaves your device

## Usage

Open the app, tap **LOG WORKOUT**, choose a workout type, adjust the exercise list if needed, then work through your sets. When done, review your entries and save. Tap **VIEW PROGRESS** from the home screen to explore per-exercise charts and history.

## Tech Stack

- Vanilla JS (no frameworks)
- IndexedDB for persistent local storage
- Service worker for offline/PWA support
- Single `index.html` — no build step required

## Development

Clone the repo and open `index.html` directly in a browser, or serve it with any static file server:

```bash
npx serve .
```

The app is deployable to GitHub Pages as-is.
