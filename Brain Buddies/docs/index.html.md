# index.html
The whole game: HTML, CSS and JS inline.

- `initSync` uses Claude's db when `window.claude` exists; otherwise `goLocal` (localStorage key `bb_state2`).
- Board: 24-space loop (`SPACES`), events, star purchase, rounds, winner.
- Brain training: Daily Check-up, unlock schedule (`UNLOCKS`), calendar, 30-day progress.
- Mini-games: runCalc, runColor, runCount, runMemory, runHead, runClock. Scoring is in `toAge(sec,best,worst)`; the bounds are first guesses.
- Tested: headless Chrome (Playwright) with pass-and-play, 12 turns, reload persistence, and opening the check-up. No errors.
