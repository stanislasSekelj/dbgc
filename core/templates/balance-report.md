# Balance report: <game name>

_Written by `/dbgc:balance`. Method: the `balance-arena` skill. Every number shows its game count and 95% margin of error._

## Run

- Date: <date> — rules version: <commit or date of rules.md>
- Players: <n> — fair share: <x%> — band: ±<y> points (<default | set in the brief>)
- Bot: <method and budget> — capped for the arena: <no | yes, at …>
- Games: <total> (<per item> per item, so each margin is at most half the band)
- Seats rotated: yes — mirror matches: yes — powers dealt as in real play: yes
- Seeds: <where the list is saved>

## Speed check

- 100 games took <time>; full run projected at <time> on <n> workers.
- Fixes before the full run: <none | copy less state | parallel | capped search>

## First-player advantage

| Seat | Win rate | Games | Inside the band |
|---|---|---|---|
| 1 | <x% ± y> | <n> | <yes / FLAGGED> |

## Powers, factions and add-ons

| Item | Win rate | Games | Takes effect | Inside the band |
|---|---|---|---|---|
| <name> | <x% ± y> | <n> | <z% of its games> | <yes / FLAGGED high / FLAGGED low> |

## Needs people (untested)

| Item | Why bots cannot measure it |
|---|---|
| <name> | <…> |

## Game length and snowballing

- Length: <average and spread> turns; items that change it notably: <…>
- The leader at one-third of the game wins <x% ± y> of games (fair share <z%>): <no snowball | snowballs>

## Flags and what to do

<For each flagged item, one line: what the numbers suggest. Fixes go through `/dbgc:tune`.>

## Tuning log

| Date | Item | Change | Before | After | Others still inside | Kept |
|---|---|---|---|---|---|---|
| <date> | <name> | <…> | <x% ± y> | <x% ± y> | <yes / no> | <yes / reverted> |
