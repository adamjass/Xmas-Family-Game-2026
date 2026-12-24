# Merry Mayhem (Xmas-2026-Game)

A Christmas family snack-and-challenge game. The whole game is a single HTML file, `merry-mayhem.html`, that the host opens by double-clicking on a MacBook. No server, login, install or internet.

## Files

- `merry-mayhem.html`: the full site (HTML, CSS and JavaScript in one file). Data saves to browser `localStorage` under the key `merryMayhem.v3`. It falls back to `merryMayhem.v2` if v3 is empty. The sprite setting (`off`, `back` or `front`) is saved under `merryMayhem.sprites`, and the house rules panel setting under `merryMayhem.rules`.
- `GAME_PLAN.md`: the source of truth for rules, snacks, the activity deck, scoring, awards and site requirements. Read it before changing behaviour.
- `data/activities.csv`: every activity, for reference only. The site does not read it. Regenerate it from `DECK` if the deck changes.
- `README.md`: one-line title only.

## How the game works

- Each player plays three rounds. A round is one snack, then one random activity. Only the activity is timed.
- The category is picked at random for each draw (move, draw, name or say). An activity is never repeated for the same player.
- Drawing is chunked: the d12 gives 1–4 is one, 5–8 is two, 9–12 is three. Move uses the full d12 as its amount. Name and say are always one.
- Move, name and say have a 30-second limit. Drawing has 120 seconds. The timer stops at the limit and records it. The judge ticks Completed and Entertaining, then saves the round.

## Scoring (current rules)

- **Time points:** `MAX_PTS[cat] × (1 - seconds / limit)`. Move, name and say max 3. Draw max 5.
- **Entertaining:** +1, judge's call, only when completed.
- **Difficulty bonus:** activity base (Standard 1, Hard 2, Really hard 3) × count (1, 2 or 3; always 1 for name and say). Only when completed.
- Not completed: 0 points for that round. The time still counts.
- Highest total points wins. **Ties share the place. No tie-break.**
- The site has no snack fields. Snacks are only in the physical game.

Key constants in `merry-mayhem.html`: `LIMITS` (seconds per category), `MAX_PTS` (instant-finish points per category), `ENTERTAINING_PTS = 1`, `DIFF` (labels and base values), `CATS` (labels and which categories are solo), `bandOf` (d12 to band), `SAYINGS` (speech bubble lines), `SVG` (sprite art). Storage key: `merryMayhem.v3`.

## Code map (`merry-mayhem.html`)

- `DECK`: the 208 activities, each with `id`, `cat` (move, draw, name or say), `diff` (index into `DIFF`) and `f(n)`, a function that returns the text for count `n`. Name and say ignore `n`.
- `state`: `players`, `activeId`, `tournament` (saved game snapshots), `gameId`, `celebratedFor`. Each player has `rounds` (`challenge` = `{item, n, roll, mult, limit}`, `time`, `ok`, `ent`, `scored`) and `used`.
- Scoring helpers: `timePts`, `bonusOf`, `breakdown`, `ptsOf`, `pts`, `tt`, `ranked`.
- Play flow: `draw` (category, then d12) → `startTimer` / `tick` / `stopTimer` → `judgeFlag` → `saveRound`. `rerun` resets a timed round.
- Players: names match by `nameKey` (lowercase, single spaces). `addPlayer` selects an existing name instead of making a second player. Tournament stats are keyed the same way.
- Dice: `DIE_FACES` builds a CSS 3D dodecahedron (12 pentagon faces, `matrix3d`). `orientCss(k)` turns the die so face k+1 faces the viewer. `spinDie` animates to it with the Web Animations API. `setDie` applies it without animating.
- Rendering: `render`, `renderPlay`, `renderScores`. The page re-renders from `state` after each action.

## Working on this repo

- No build step and no dependencies. Open `merry-mayhem.html` in a browser to test.
- A quick headless check: load the file with Playwright (Chromium at `/opt/pw-browsers/chromium`), add two players, roll, start, press Done, tick Entertaining, save three rounds, then check the Scores tab. Watch for page errors. Use `button:has-text(...)` selectors, since plain text matches can hit paragraphs.
- Keep `GAME_PLAN.md` and `merry-mayhem.html` in sync. If you change a rule, change both.
- Development branch: `claude/gracious-hamilton-342xcm`. Do not open a PR unless asked.
- Commit messages: no model names.

## Open decisions

- Review the difficulty levels in `DECK` and the deck list in `GAME_PLAN.md`.
- The points caps (3 for move, name and say; 5 for drawing), the 2-minute drawing limit, and the amount multiplier (×1, ×2, ×3) are starting points. Tune after a test run.
- Not yet tested on the MacBook or in other browsers.
