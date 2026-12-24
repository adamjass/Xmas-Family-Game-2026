# Merry Mayhem (Xmas-2026-Game)

A Christmas family snack-and-challenge game. The whole game is a single HTML file, `index.html`, that the host opens by double-clicking on a MacBook. No server, login, install or internet.

## Files

- `index.html`: the full site (HTML, CSS and JavaScript in one file). Data saves to browser `localStorage` under the key `merryMayhem.v1`.
- `GAME_PLAN.md`: the source of truth for rules, snacks, the activity deck, scoring, awards and site requirements. Read it before changing behaviour.
- `README.md`: one-line title only.

## How the game works

- Each player plays three rounds. A round is one snack, then one random activity. Only the activity is timed.
- Each player gets one **move**, one **draw** and one **talk** slot (talk is name or say), in random order. An activity is never repeated for the same player.
- The judge rolls the double dice. The total (2–12) is the amount, and it goes into the activity text.
- The timer stops at 30 seconds and records 30.0. The judge ticks Completed and Entertaining, then saves the round.

## Scoring (current rules)

- **Time points:** `(30 - seconds) / 10`. Instant is 3, 20s is 1, 30s is 0.
- **Entertaining:** +1, judge's call, only when completed.
- **Difficulty bonus:** activity base (Standard 1, Hard 2, Really hard 3) × amount multiplier (1–4 is ×1, 5–8 is ×2, 9–12 is ×3). Only when completed.
- Not completed: 0 points for that round. The time still counts.
- Highest total points wins. **Ties share the place. No tie-break.**
- Snacks are a free-text note per round. Nothing about snacks affects scoring.

Key constants in `index.html`: `TIME_LIMIT = 30`, `TIME_DIVISOR = 10`, `ENTERTAINING_PTS = 1`, `DIFF` (labels and base values), `multOf` (amount multiplier).

## Code map (`index.html`)

- `DECK`: the 21 activities, each with `id`, `cat` (move, draw, name or say), `diff` (index into `DIFF`) and `f(n)`, a function that returns the text for amount `n`.
- `state`: `players`, `activeId`, `snacks` (one per round), `snackNotes`, `awards`. Each player has `order`, `rounds` (`challenge` = `{item, n, dice}`, `time`, `ok`, `ent`, `scored`), `used`, `note`, `chaotic`, `unlucky`.
- Scoring helpers: `timePts`, `bonusOf`, `breakdown`, `ptsOf`, `pts`, `tt`, `ranked`.
- Play flow: `draw` (rolls the dice) → `startTimer` / `tick` / `stopTimer` → `judgeFlag` → `saveRound`. `rerun` resets a timed round.
- Rendering: `render`, `renderPlay`, `renderScores`. The page re-renders from `state` after each action.

## Working on this repo

- No build step and no dependencies. Open `index.html` in a browser to test.
- A quick headless check: load the file with Playwright (Chromium at `/opt/pw-browsers/chromium`), add two players, roll, start, press Done, tick Entertaining, save three rounds, then check the Scores tab. Watch for page errors. Use `button:has-text(...)` selectors, since plain text matches can hit paragraphs.
- Keep `GAME_PLAN.md` and `index.html` in sync. If you change a rule, change both.
- Development branch: `claude/keen-curie-snqm4q`. Do not open a PR unless asked.
- Commit messages: no model names.

## Open decisions

- Review the difficulty levels in `DECK` and the deck list in `GAME_PLAN.md`.
- The ÷10 time scale and the amount multiplier (×1, ×2, ×3) are starting points. Tune after a test run.
- The double dice total is used as the amount. The verb is set by the player's slot, not by the dice.
- Not yet tested on the MacBook or in other browsers.
