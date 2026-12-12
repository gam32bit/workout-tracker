# Devlog

## Now
_Updated 2026-12-12_

- **Works:** Logging workouts with last-session comparisons, charts, history, notes and backups. New this session: archive a workout (swipe left or Edit, then Archive; bring it back from "Archived workouts" at the bottom of Select workout) and a scroll dial for timed exercises (tap the time, swipe up for +5s).
- **Half-done:** The dial and the swipe were only tested in a desktop headless browser with a mouse and keyboard, never with a real finger flick on a phone. Committed on a branch, not pushed or live yet.
- **Next:** Push the branch and merge it so it reaches the phone. Then try both on the phone: swipe-archive-unarchive, and flick the dial on a Planks set. Decide the open questions below (confirm on Archive? one wheel or minutes+seconds wheels?).

## 2026-12-12 — devlog started
Mobile-first, single-file PWA for logging gym sessions and tracking progressive overload. Data lives only on the device (IndexedDB), with JSON export/import for backup. The devlog began this session; earlier history is in `git log` and the merged PRs.

## 2026-12-12 — Archive workouts, time dial for timed sets

The time dial is a single wheel in 5s steps, as asked, rather than the iPhone-timer style with separate minutes and seconds wheels. That makes long activities (a 45-minute ride) slow to dial in. So the wheel caps at 30 minutes (it stretches to fit a longer current value), and "Type a time instead" sits in the sheet as the escape hatch. If long sessions become common, revisit the two-wheel layout. The wheel also lists the exact current value when it isn't a multiple of 5 (e.g. a 47s stopwatch time). Opening it never silently rounds that value; it only changes if you scroll. Archive has no confirm because it's reversible. Delete keeps its confirm. Unresolved: whether a mis-swipe hiding a workout is annoying enough to want a confirm. Behaviour change worth remembering: backup import used to skip every record named like a built-in (Full Body, etc.). That meant a deleted built-in came back after a restore, and an archived one would have too. Now import takes any type record the device doesn't already have.
