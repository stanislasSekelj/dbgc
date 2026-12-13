# Phase 5 — balance: bots and the arena

**Command:** `/dbgc:balance`
**Goal:** Bots that play to win, and a measured win rate with a margin of error for every seat, power, faction and add-on. Anything outside the band is flagged before players meet it.
**Reads:** `design/game-brief.md`, `design/rules.md` (the powers table and bot notes), `design/status.md`.
**Writes:** bots and an arena script in the game's code; `design/balance-report.md` (from `core/templates/balance-report.md`).
**Skills:** `balance-arena`.

## Steps

1. Build the bots on the legal-moves operation, one per difficulty from the brief. Difficulty comes from how much a bot may think (search depth, time, simulations), never from deliberately bad moves. In hidden-information games, bots sample what they cannot see; they never read the full state.
2. Check that the bots use every power: each power's bot note is implemented, and the arena counts how often each power actually takes effect.
3. Build the arena: headless games with rotated seats, mirror matches, and powers dealt as in real play.
4. Compute how many games are needed from the margin-of-error table and the band (see the skill). Write the number and the reason into the report.
5. Run the speed check: time 100 games and project the full run. If it is over about 30 minutes, fix the cause first (copy less state, run in parallel, or cap the search and say so in the report).
6. Run the full arena and write `balance-report.md`.
7. If anything is flagged, offer `/dbgc:tune`. Do not change rules here without the person's agreement.

## Exit check

- [ ] The 100-game speed check ran and its projection is in the report.
- [ ] Every power took effect in a meaningful share of the games it was in (the report lists the rate).
- [ ] Every seat, power, faction and add-on is inside the band, or tagged "needs people" and listed as untested.
- [ ] Every number in the report shows its game count and margin of error.
- [ ] `design/status.md`: phase 5 done (or "flagged, tuning"), next is `/dbgc:tune` or `/dbgc:online`.
