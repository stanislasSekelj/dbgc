# Phase 3 — prototype: the engine, played by the agent

**Command:** `/dbgc:prototype`
**Goal:** The whole game running headless, passing the contract checks, and played to the end by the agent and by random bots. No interface for people yet: the person's first game is the good-looking one, with its rulebook, built in phase 4.
**Reads:** `design/game-brief.md`, `design/rules.md`, `design/status.md`.
**Writes:** the game's code in the chosen stack, and the prototype section of `design/status.md` (how to run the text interface, how to run the checks).
**Skills:** `rules-spec` (contract and checks). This phase is where DBGC's one hard rule is enforced.

## Steps

1. Set up the project in the stack from the brief. Keep the game logic in its own module or folder, with no imports from the interface.
2. Build the headless game first: the five operations from the contract (start from a seed, active players, legal moves per player, apply a player's move, player view). All randomness comes from the seeded generator, never from the system clock or a global random function.
3. Keep every number the rules use (costs, counts, points to win, power values) and every name in one data file or module that the engine reads. The interface and the rulebook will read the same file, so balance tuning later changes all three at once.
4. Build a random bot (it picks any legal move) and a plain-text interface: print the player view, list the legal moves with numbers, read a number. The text interface is how the agent plays; people never see it.
5. Run the contract checks from the `rules-spec` skill: random games to the end, same seed gives same game, no hidden information in player views, no softlock, and so on. Fix until they all pass.
6. Play full games yourself through the text interface, one per player count, looking for missing moves, rules that feel wrong and turns with nothing interesting to do. Fix rules bugs now, and update `rules.md` if a rule changes.
7. Write down, in `status.md`, anything about the game's feel the person should decide (a turn that drags, a power that never matters). Ask them now if it changes the rules; otherwise it waits for their first game in phase 4.

## Why no interface yet

A plain interface built only to be replaced costs nearly as much as a good one, and a game that looks like a spreadsheet is no fun to test: the person can't tell whether the rules are dull or the screen is. So the person's first game is the real one. The text interface and the bots catch the rule bugs first, cheaply.

## Exit check

- [ ] All contract checks pass, and the command to run them is written in `status.md`.
- [ ] A seed plus a move list replays a game exactly.
- [ ] Numbers and names live in one data file the engine reads.
- [ ] The agent has played at least one full game per player count through the text interface.
- [ ] `design/status.md`: phase 3 done, next is `/dbgc:art`.
