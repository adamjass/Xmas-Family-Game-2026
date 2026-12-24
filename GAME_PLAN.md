# Merry Mayhem
*A Christmas family snack-and-challenge game*

(Working title. It was "M&M Mayhem", but the snack can now be anything.)

# Part 1: The game

## How it works

Each player completes three rounds. A round is one snack, then one random activity. Only the activity is timed. Points come from time, with a bonus for hard challenges. The highest total points wins. Ties go to the lowest total time.

1. **Snack table:** Eat or drink the round's snack while standing or sitting still. There is no rush, because it is off the clock. *(Standard)*
2. Show the snack judge that your mouth is empty. *(Hard)*
3. Walk to the **activity table**. The judge draws your challenge on the MacBook for everyone to see. *(Standard)*
4. The judge reads it out, checks you are ready, and starts the timer. *(Standard)*
5. Finish the challenge. The judge stops the timer, confirms the challenge was completed and saves the round. *(Standard)*
6. Repeat until you have done three rounds. *(Hard)*

## Snacks

The host decides on the day, using whatever is around. Pick a snack for each round, or draw one at random. Everyone gets the same snack in the same round, apart from dietary or age swaps.

| Type | Ideas |
|---|---|
| Quick | Small chocolates, a small cookie, a few crackers |
| Slow | Carrot sticks, apple slices, a clementine |
| Drink | A small glass of water, milk or juice |

- Check allergies and dietary needs first, and have a swap ready.
- Cut or replace choking risks for young children, such as raw carrot, nuts and small round candy.
- Keep drinks small. No chugging contests.

## Rules

- One physical, one drawing, and one dexterity or silly challenge per player, in random order.
- Each challenge has a 30-second limit. At the limit, record 30 seconds and move on.
- The judge decides when a challenge is done. Artistic quality does not matter.
- Players can ask for an easier or seated version, or redraw a challenge that does not suit them, with no penalty.
- Walk, don't run. Keep the route clear.
- Players run in small groups. Those waiting can eat, judge or cheer. With 11 players, use four pairs and one trio.
- Rotate the snack judge and activity judge so that everyone gets to play.

## Scoring

Each round scores points from time, plus a difficulty bonus for hard challenges.

- **Time points:** (30 minus your seconds) ÷ 10. Instant is 3 points, 20 seconds is 1, 30 seconds is 0.
- **Difficulty bonus** (added only when completed): Standard +0, Hard +1, Really hard +2.
- **Not completed:** 0 points for that round. The time still counts toward the tie-break.

The judge ticks **Completed** before saving. The site shows the breakdown for each round.

**Difficulty levels:** every challenge in the deck has a level: Standard, Hard or Really hard. The levels in the deck are a starting guess. The host should review them before the party, since a bonus only works if the levels are fair.

Judges score the same way every time, so there is no subjective scoring.

## Awards

- **Christmas Champion:** most points, with ties broken by lowest total time
- **Most Chaotic:** host's choice, using the run notes
- **Most Unlucky:** host's choice, using the run notes
- **Tie-break:** one extra mystery challenge

## Challenge deck

Each challenge has a difficulty level: **Standard** (+0), **Hard** (+1) or **Really hard** (+2). Levels below are a starting guess.

**Physical**
1. Do 10 jumping jacks, or 10 arm raises.
2. Do 5 two-foot hops.
3. Do 5 squats.
4. Clap above your head 10 times.
5. Dance for 5 seconds.
6. Stand on one foot for 5 seconds.

**Drawing**

7. Draw a monkey. *(Standard)*
8. Draw a car. *(Standard)*
9. Draw Santa Claus. *(Hard)*
10. Draw a snowman. *(Standard)*
11. Draw a bicycle. *(Hard)*
12. Draw a pizza. *(Standard)*

**Dexterity**

13. Stack 5 plastic cups into a pyramid. *(Really hard)*
14. Balance a spoon on your nose for 3 seconds. *(Really hard)*
15. Toss a soft ball into a bucket. *(Hard)*
16. Put 3 clothespins on your shirt. *(Hard)*

**Silly**

17. Name 5 Christmas-related things. *(Standard)*
18. Say "Peter Piper picked a peck of pickled peppers." *(Really hard)*
19. Do your best reindeer impression. *(Standard)*
20. Sing one line of "Jingle Bells." *(Hard)*

## Supplies

- **Snack table:** snacks, cups or bowls, napkins
- **Activity table:** MacBook and charger, paper, pencils or crayons, 5 plastic cups, 3 clothespins, soft ball, bucket, spoon

# Part 2: The site

## Setup

- One HTML file, opened by double-clicking it on the MacBook. No server, login, install or internet needed.
- Data saves automatically in that browser and survives a refresh or restart.
- Text on the Play screen is readable from across a room.

## Layout

A short rules panel stays on the side and can be hidden. The main area has two tabs.

**Play tab** (at the activity table)
- Add a player by name at any time, including mid-game. Rename or remove players.
- Pick the player who has just arrived. The site shows which round they are on.
- A big **Draw challenge** button runs a short number animation, then shows the number and challenge full size.
- The draw follows the balanced mix above and never repeats a challenge for the same player. **Redraw** is available.
- **Start** and **Done** buttons run the timer, which stops at 30 seconds. The score then saves to that player and round.
- Show the current round's snack, typed in by the host or drawn at random from an editable list.
- After the timer stops, the judge confirms **Completed** and presses **Save round**. The site shows the points breakdown. **Run again** resets the timer for that challenge.

**Scores tab**
- One row per player: round 1, 2 and 3 times, completed ticks and points, total points and time, and notes.
- Players who have finished all three rounds are ranked by most points, then lowest total time. Others are marked as in progress.
- Any score can be corrected by hand.
- Each player has a free-text note and quick tags for **Chaotic** and **Unlucky**.
- An awards area shows the champion, and lets the host pick the other two winners.

**New game**
- Clears players, scores and notes after a confirmation. Used to wipe test data before the real game.
- Offers to keep the player names and snack list.

## Not in version 1

- Separate phones or screens, accounts, online sharing
- Automatic heat pairing
- Editing the challenge deck on the page
- Sound effects
