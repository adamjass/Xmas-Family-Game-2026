# Merry Mayhem
*A Christmas family snack-and-challenge game*

(Working title. It was "M&M Mayhem", but the snack can now be anything.)

# Part 1: The game

## How it works

Each player completes three rounds. A round is one snack, then one random activity. Only the activity is timed. Points come mostly from time, plus bonuses for hard activities and for being entertaining. The highest total points across three rounds wins.

1. **Snack table:** Eat or drink the round's snack while standing or sitting still. There is no rush, because it is off the clock.
2. Show the snack judge that your mouth is empty.
3. Walk to the **activity table**. The judge rolls the double dice and the activity appears on the MacBook for everyone to see.
4. The judge reads it out, checks you are ready, and starts the timer.
5. Finish the activity. The judge stops the timer, confirms it was completed, adds the entertaining bonus if earned, and saves the round.
6. Repeat until you have done three rounds.

## Snacks

The host decides on the day and types the snack for each round. Everyone gets the same snack in the same round, apart from dietary or age swaps. The site has a free notes box for snack ideas. Nothing in it affects scoring.

- Check allergies and dietary needs first, and have a swap ready.
- Cut or replace choking risks for young children, such as raw carrot, nuts and small round candy.
- Keep drinks small. No chugging contests.

## Rules

- Each activity's category is picked at random: **move**, **draw**, **name** or **say**. Move and draw use the dice (1–4 is one, 5–8 is two, 9–12 is three). Name and say are always one.
- Drawing is chunked. The d12 sets the count: 1–4 is one, 5–8 is two, 9–12 is three. Move uses the full d12 as its amount, so a 9 means 9 of them. The activity list below shows the starter set; the full deck is in `index.html`.
- An activity is never repeated for the same player.
- Move, name and say have a 30-second limit. Drawing has a 2-minute limit. At the limit, record the limit and move on.
- The judge decides when an activity is completed. Artistic quality does not matter.
- Players can ask for an easier or seated version, or re-roll an activity that does not suit them, with no penalty. A seated or easier version still earns the difficulty bonus.
- Walk, don't run. Keep the route clear.
- Players run in small groups. Those waiting can eat, judge or cheer. With 11 players, use four pairs and one trio.
- Rotate the snack judge and activity judge so that everyone gets to play.

## Scoring

Each round scores points from time, with bonuses. Nothing counts unless the activity is completed.

- **Time points:** fall in a straight line from the top score at instant to 0 at the limit. Move, name and say are worth up to 3 (30-second limit). Drawing is worth up to 5 (2-minute limit). Example: a move at 15 seconds is 1.5, a drawing at 60 seconds is 2.5.
- **Entertaining (+1):** the judge's call. Made the room laugh, groan or cheer.
- **Difficulty bonus:** the activity's level multiplied by the amount multiplier.
  - Activity level (base): Standard 1, Hard 2, Really hard 3.
  - Count multiplier, from the d12: 1–4 is ×1, 5–8 is ×2, 9–12 is ×3. Name and say are always ×1.
  - Example: draw 3 bicycles (Hard) = 2 × 3 = 6. Draw 1 bicycle = 2 × 1 = 2.
- **Not completed:** 0 points for that round. The time still counts.

The judge does not award points in any other way. The site shows the breakdown for each round before the judge saves it.

## Awards

- **Christmas Champion:** most points. Ties share the place, and there is no tie-break.

## Activity deck

The category comes up first, at random. Move and draw activities then roll one d12 for the count (1 to 3). Name and say activities are always one. The deck has 105 activities in total, so repeats are rare.

Activity levels (base points) are a starting guess. The host should review them before the party.

**Move**
1. Do N jumping jacks. *(Standard)*
2. Do N squats. *(Standard)*
3. Clap above your head N times. *(Standard)*
4. Hop on two feet N times. *(Hard)*
5. Dance for N seconds. *(Standard)*
6. Stand on one foot for N seconds. *(Hard)*
7. Toss a soft ball into the bucket N times. *(Hard)*
8. Balance a spoon on your nose for N seconds. *(Really hard)*

**Draw**
9. Draw N monkeys. *(Standard)*
10. Draw N cars. *(Standard)*
11. Draw N snowmen. *(Standard)*
12. Draw N pizzas. *(Standard)*
13. Draw N bicycles. *(Hard)*
14. Draw N Santa Clauses. *(Hard)*

**Name** (talk)
15. Name N Christmas things. *(Standard)*
16. Name N reindeer. *(Standard)*
17. Name N Christmas songs. *(Standard)*
18. Name N red things. *(Standard)*

**Say** (talk)
19. Say the Peter Piper tongue twister N times. *(Really hard)*
20. Say "Ho ho ho" N times. *(Standard)*
21. Do a reindeer impression N times. *(Hard)*

"N" is the dice total. The singular is used when N is 1.

## Supplies

- **Snack table:** snacks, cups or bowls, napkins
- **Activity table:** MacBook and charger, one d12 (or a dice app), soft ball, bucket, spoon

# Part 2: The site

## Setup

- One HTML file, opened by double-clicking it on the MacBook. No server, login, install or internet needed.
- Data saves automatically in that browser and survives a refresh or restart.
- Settings (header button): background sprites can be Off, Background (behind the cards) or Foreground (over everything, the default). The house rules panel can be shown or hidden here. Saved in that browser.
- Text on the Play screen is readable from across a room.

## Layout

A short rules panel stays on the side. It can be hidden from Settings. The main area has two tabs.

**Play tab** (at the activity table)
- Add a player by name at any time, including mid-game. Rename or remove players.
- One person per name. Capitals and extra spaces don't count, so typing "bo" after "Bo" picks the same Bo and their rounds add up. Renaming someone to a name already in use is refused.
- While the clock runs, it shows seconds out of the limit (for example 12.3 / 30s) and the points the round would give if stopped now.
- Pick the player who has just arrived. The site shows which round they are on.
- A big **Draw challenge** button shows a category at the top, then rolls a d12 below it that sets the count. The activity appears full size with its category, difficulty and count multiplier.
- An activity is never repeated for the same player. **Can’t do it? New challenge** is available any time before the round is saved. The clock stops, the time is thrown away, and a new challenge is drawn with no penalty.
- **Start** and **Done** buttons run the timer. It stops at the limit: 30 seconds, or 2 minutes for drawing.
- The judge ticks **Completed** and **Entertaining**, sees the points breakdown, and presses **Save round**. **Run again** resets the timer for that activity.

**Scores tab**
- One row per player: round 1, 2 and 3 times, completed and fun ticks, total points and time, and notes.
- Players who have finished all three rounds are ranked by most points. Ties share the place. Others are marked as in progress.
- Any score can be corrected by hand.
- When every player has finished all three rounds, a pop-up offers to go to the scores. The scores page then plays confetti and a big winner pop-up that can be closed. A button replays it.
- The Champion card shows the winner. Chaotic and Unlucky are judged each round, so there are no tags or notes here.

**New game**
- Clears scores after a confirmation. Used to wipe test data before the real game.
- Offers to keep the player names, and to save the finished game to the tournament first.

**Tournament tab**
- Holds every game saved with "New game". Nothing is lost when a new game starts.
- Ranks each player by their best game, with average and games played.
- A game log shows each saved game. **Wipe tournament** clears only this history, never the current game.

## Not in version 1

- Separate phones or screens, accounts, online sharing
- Automatic heat pairing
- Editing the activity deck on the page
- Sound effects
- Tie-break challenge
