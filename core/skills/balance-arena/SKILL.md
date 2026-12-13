---
name: balance-arena
description: Measure a board game's balance with bots that play to win, in a headless arena. Gives every seat, power, faction and add-on a win rate with a margin of error, flags anything outside the fair-share band, and tunes flagged items. Use when building game bots, running balance tests, deciding how many games to simulate, writing a balance report, or fixing an overpowered or useless power.
---

# Balance through a bot arena

Balance claims come with a game count and a margin of error. Nothing is "probably fine".

This skill needs the headless contract (see the `rules-spec` skill). Bots pick from `legalMoves`; the arena calls `start` and `apply`.

## The band (settled decision)

- **Fair share** = 1 ÷ player count (25% at 4 players).
- **Band** = fair share ± 20% of the fair share, **at most ±4 points**. That gives ±4 points at 2 to 5 players and ±3.3 at 6.
- The game brief can set another band; use it if it does.
- An item is **flagged** when its whole margin of error sits outside the band: the lower end above the top of the band, or the upper end below the bottom.
- The arena runs enough games that each margin of error is **at most half the band**. Compute the count; never guess it. See [references/game-counts.md](references/game-counts.md).

## The rules of the arena

1. **Bots play to win.** Difficulty comes from how much a bot may think (search depth, time, simulations), never from deliberately bad moves. The strongest bot is the one used for balance. In hidden-information games, bots sample what they cannot see instead of peeking. See [references/bots.md](references/bots.md).
2. **Bots must use every power.** Each power ships with a bot note (in `rules.md`) on how a bot plays it. The arena records how often each power actually takes effect; a power that never fires looks weak only because bots ignore it.
3. **Seats rotate**, so first-player advantage is measured on its own line and never blamed on a power.
4. **Mirror matches**: every seat runs the same bot, so differences come from the game itself.
5. **Powers are dealt as in real play**, so each power meets every other power and every seat.
6. **"Needs people."** Powers whose strength depends on human behaviour (trading, bluffing, alliances) are tagged in the rules. The report lists them as untested, and the game can deal them only when enough humans play.

## The run

1. Compute the games needed ([references/game-counts.md](references/game-counts.md)).
2. **Speed check first:** time 100 games and project the full run. If the projection is over about 30 minutes, fix the cause before launching. See [references/arena.md](references/arena.md).
3. Run the full arena. Save the seed of every game, so any odd result can be replayed.
4. Write `design/balance-report.md` from `core/templates/balance-report.md`.

## What the report shows

- Win rate per seat, power, faction and add-on, each with its game count, margin, and flag.
- How often each power actually takes effect.
- Effect on game length, and whether an early lead snowballs (does the leader at one-third of the game win far more than their share?).
- First-player advantage on its own line.
- The "needs people" list, as untested.
- The speed check result, and whether bot search was capped.

## Tuning

For each flagged item, propose one small change (a cost, a limit, a number), rerun, and keep it only if the item moves inside the band without pushing another one out. Log every attempt. The full method is in [references/arena.md](references/arena.md#tuning).
