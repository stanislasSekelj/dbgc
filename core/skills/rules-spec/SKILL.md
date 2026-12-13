---
name: rules-spec
description: Write a board game's rules so they leave nothing open, and check the headless contract: the five operations (start from a seed, active players, legal moves per player, apply a move, player view) that let the game run with no interface. Use when writing or changing game rules, when building or testing a game's core logic, or before bots, balance testing or online play.
---

# Rules spec and the headless contract

Every game built with DBGC must be playable by code alone, with no screen attached. That is DBGC's one hard rule. Bots, balance testing, online play, replays and the agent playing its own game all depend on it.

## The contract in one table

| Operation | What it does |
|---|---|
| Start | Creates a new game from a player count, the chosen options and a random seed |
| Active players | Lists who may act right now: one player in a turn-based game, several during simultaneous picks or a reaction window |
| Legal moves (player) | Lists every move that player may make right now, including passing on a reaction |
| Apply (player, move) | Plays one move for that player and returns the new game state |
| Player view (player) | Returns what that player may see, with other players' hidden cards and secrets removed |

The names, language and file layout are the game's own choice. Only the behaviour is required. Full detail, including simultaneous moves and reactions: [references/headless-contract.md](references/headless-contract.md).

Two rules people break most often:
- **All randomness comes from the seed.** No system clock, no global random function, no random in the interface. Otherwise replays and balance numbers mean nothing.
- **The game logic never imports the interface.** The interface calls the game, never the other way round.

## When writing rules

Use the template `core/templates/rules.md`. Number every rule. Then run the ambiguity sweep in [references/ambiguity-sweep.md](references/ambiguity-sweep.md) before calling the rules done.

Rules are written in the game's own words, with its own component names, even when the brief asks for faithful rules. Mechanics can be reused; rule text, names and art cannot.

## When checking the contract

Run the checks in [references/contract-checks.md](references/contract-checks.md). Write them as automated tests in the game's own test tool, so they rerun after every rule change. A phase that depends on the contract (prototype, balance, online) does not pass while any check fails.

## Playing the game yourself

After every rule change, play a few rounds through the plain-text interface: print the player view, list the legal moves with numbers, pick one. Look for moves that should exist and don't, moves that shouldn't exist, and turns where nobody can act.
