# Rules: <game name>

_Written by `/dbgc:rules`. Every rule is numbered. Written in the game's own words, with its own component names._

## 1. Components

| Component | How many | Notes |
|---|---|---|
| <piece, card, token, board space, counter> | <n> | <per player count, if it changes> |

## 2. Setup

2.1 <…>

## 3. A turn

3.1 <structure of a turn, phase by phase>

## 4. Moves

4.1 <each move: who may make it, when, what it costs, what it does>

## 5. Scoring and the end of the game

5.1 <every way the game can end>
5.2 <ties and tie-breakers>

## 6. Edge cases

_From the ambiguity sweep (in the `rules-spec` skill)._

6.1 <running out, simultaneous effects, no legal move, a player leaving, …>

## 7. The headless contract

How the five operations map to this game.

| Step of a turn | Active players | Legal moves | Hidden from others |
|---|---|---|---|
| <step> | <who> | <which moves, including pass> | <what> |

- **Start:** options are <…>; the seed drives <every source of randomness, listed>.
- **Player view:** each player sees <…>; never <…>.
- **State changes:** `apply` <returns a new state | changes the state and can be undone>.

## 8. Powers, factions and add-ons

| Name | What it does | Bot note: how a bot plays it | Needs people |
|---|---|---|---|
| <name> | <one line> | <when to use it, what it is worth> | <yes / no> |

## 9. Changes

| Date | Rule | Change | Why |
|---|---|---|---|
| <date> | <n.n> | <…> | <playtest / tuning / …> |
