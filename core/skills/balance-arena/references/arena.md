# Running the arena

## Setup

For each game:

1. Pick a seed. Record it.
2. Deal powers, factions and add-ons exactly as real play would (random from the seed, with the same restrictions).
3. Rotate seats: across the run, every bot and every power sits in every seat equally often.
4. All seats run the same bot at the same budget (mirror match).
5. Play to the end through `apply`. Record: winner(s), scores, game length in turns and moves, who led at one-third of the game, and for every power how often it took effect.

Ties: count a shared win as a fraction (two winners each get half a win), and say so in the report.

Skip powers tagged "needs people" from the flagging, but still deal them, so other powers meet them. List them as untested.

## The speed check

Before the full run, time 100 games with the arena's bot and budget, then:

```
projected minutes = (time for 100 games) × (total games ÷ 100) ÷ parallel workers
```

If the projection is over about 30 minutes, fix the cause before launching, in this order:

1. **Copy less state per simulated move.** Searching bots copy the state thousands of times per move. Copy only what changes, use structural sharing, or apply-and-undo instead of copying. This is usually a 10× gain or more.
2. **Run games in parallel**, one per processor core (worker threads, processes, or the stack's equivalent). Each game is independent.
3. **Cap the bot's search** for the arena, and say in the report that it was capped and at what budget.

Record the 100-game time, the projection, and any fix in the report.

## Analysis

For each seat, power, faction and add-on:

- games it was in, wins, win rate, 95% margin (see `game-counts.md`), band, flag;
- how often it took effect.

Across the run:

- **Game length**: average and spread, and per power, whether games with it are notably shorter or longer.
- **Snowball**: the win rate of the player leading at one-third of the game. Far above fair share means an early lead decides the game.
- **First-player advantage**: the seat win rates, on their own line.

## Tuning

`/dbgc:tune` runs this loop for each flagged item, furthest from the band first:

1. Look at why: win rate, how often it fires, game length, snowball.
2. Propose the smallest change that could work: a cost, a limit, a number. If more than one fits, give the person two or three options with their trade-offs.
3. Apply it with the person's agreement, update `rules.md`, and rerun the contract checks.
4. Rerun the arena.
5. **Keep it only if** the item is now inside the band **and** no other item left the band. Otherwise revert.
6. Log the attempt in the report: change, before, after, kept or reverted.

A seat flagged for first-player advantage is fixed with a starting compensation (an extra resource, a later first pick for the first player), tested the same way.
