# Phase 3 — prototype: playable and plain

**Command:** `/dbgc:prototype`
**Goal:** A game that runs headless, passes the contract checks, and has the simplest interface that lets the person play one full game. No art, no network.
**Reads:** `design/game-brief.md`, `design/rules.md`, `design/status.md`.
**Writes:** the game's code in the chosen stack, and the prototype section of `design/status.md` (how to run it, how to run the checks).
**Skills:** `rules-spec` (contract and checks). This phase is where DBGC's one hard rule is enforced.

## Steps

1. Set up the project in the stack from the brief. Keep the game logic in its own module or folder, with no imports from the interface.
2. Build the headless game first: the five operations from the contract (start from a seed, active players, legal moves per player, apply a player's move, player view). All randomness comes from the seeded generator, never from the system clock or a global random function.
3. Build a random bot (it picks any legal move) and a plain-text interface: print the player view, list the legal moves with numbers, read a number. The text interface is how the agent plays.
4. Run the contract checks from the `rules-spec` skill: random games to the end, same seed gives same game, no hidden information in player views, no softlock, and so on. Fix until they all pass.
5. Play a few rounds yourself through the text interface after every rule change, looking for missing moves and rules that feel wrong.
6. Build the simplest playable visual interface for the target device (plain shapes and text, no styling work). In the browser: one page, the board as plain shapes, buttons for moves.
7. Ask the person to play one full game, against bots or pass-the-device, and to note anything that felt off. Fix rules bugs now, and update `rules.md` if a rule changes.

## What "plain" means

Plain is a deliberate choice, not a lack of effort: system fonts, flat neutral colours, labels on everything. Styling before the rules are fun gets thrown away. Art comes in phase 5.

## Exit check

- [ ] All contract checks pass, and the command to run them is written in `status.md`.
- [ ] A seed plus a move list replays a game exactly.
- [ ] The agent has played at least one full game through the text interface.
- [ ] The person has played one full game and their notes are handled or listed.
- [ ] This is the first playable version: record the date in `status.md`.
- [ ] `design/status.md`: phase 3 done, next is `/dbgc:balance` (or `/dbgc:art` if the game has no powers, factions or add-ons and the person wants to skip the arena).
