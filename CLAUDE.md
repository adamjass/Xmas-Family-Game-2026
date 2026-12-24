# Merry Mayhem (Xmas-2026-Game)

A Christmas family snack-and-challenge game. The whole game is a single HTML file, `index.html`, that the host opens by double-clicking on a MacBook. No server, login, install or internet.

## Files

- `index.html`: the full site (HTML, CSS and JavaScript in one file). Data saves to browser `localStorage` under the key `merryMayhem.v1`.
- `GAME_PLAN.md`: the source of truth for the game rules, snacks, challenge deck, scoring, awards and site requirements. Read it before changing behaviour.
- `README.md`: one-line title only.

## How the game works

- Each player plays three rounds. A round is one snack, then one random challenge. Only the challenge is timed.
- Each challenge is one of four categories (physical, drawing, dexterity, silly). Each player gets one physical, one drawing and one "fun" (dexterity or silly), in random order. A challenge is never repeated for the same player.
- The timer stops at 30 seconds and records 30.0. The judge confirms whether the challenge was completed, then saves the round.

## Scoring (current rules)

- **Time points** per round: `(30 - seconds) / 10`. Instant is 3, 20s is 1, 30s is 0.
- **Difficulty bonus** per challenge, added only when completed: Standard +0, Hard +1, Really hard +2.
- Not completed: 0 points for that round. The time still counts.
- Highest total points wins. Ties go to the lowest total time. A tie on both goes to a mystery tie-break challenge.
- Difficulty levels live in the `DECK` array in `index.html` (and in the deck list in `GAME_PLAN.md`). They are a starting guess and need the host's review.

Key constants in `index.html`: `TIME_LIMIT = 30`, `TIME_DIVISOR = 10`, `DIFF` (labels and bonuses).

## Code map (`index.html`)

- `DECK`: the 20 challenges, each with `id`, `cat`, `diff` (index into `DIFF`) and `text`.
- `state`: `players`, `activeId`, `snacks` (one per round), `snackPool`, `awards`. Each player has `order`, `rounds` (`challenge`, `time`, `ok`, `scored`), `used`, `note`, `chaotic`, `unlucky`.
- Scoring helpers: `timePts`, `bonusOf`, `ptsOf`, `pts`, `tt`, `ranked`.
- Play flow: `draw` → `startTimer` / `tick` / `stopTimer` → `judgeOk` → `saveRound`. `rerun` resets a timed round.
- Rendering: `render`, `renderPlay`, `renderScores`. The page re-renders from `state` after each action.

## Working on this repo

- No build step and no dependencies. Open `index.html` in a browser to test.
- A quick headless check: load the file with Playwright (Chromium at `/opt/pw-browsers/chromium`), add two players, draw, start, press Done, save three rounds, then check the Scores tab. Keep an eye on the page errors.
- Keep `GAME_PLAN.md` and `index.html` in sync. If you change a rule, change both.
- Development branch: `claude/keen-curie-snqm4q`. Do not open a PR unless asked.
- Commit messages: no model names. Include the session trailer only if it is wanted.

## Open decisions

- Review the difficulty levels in `DECK` and the deck list in `GAME_PLAN.md`.
- The ÷10 time scale is a starting point and may need tuning after a test run.
- "Entertaining" was dropped from scoring. It can come back as a small bonus if wanted.
- Not yet tested on the MacBook or in other browsers.
