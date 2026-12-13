# Bots that play to win

Bots are built on the headless contract. They read only what the contract gives them: the player view and the legal moves. They never read the full state, even in a test.

## Levels

Difficulty is how much a bot may think, never how often it blunders.

| Level | How it decides |
|---|---|
| Random | Any legal move. Used only for contract checks. |
| Greedy | Tries each legal move one step ahead and scores the result with an evaluation function. |
| Search | Looks several moves ahead (for example Monte Carlo tree search, or minimax for 2-player games without luck), within a budget of time or simulations. |

The brief's difficulty levels map to budgets of the search bot (100, 1,000, 10,000 simulations, say). The arena uses the strongest level the speed check allows.

## Picking a method by game type

- **2 players, no luck, no hidden information** (abstract strategy): minimax with alpha-beta pruning, or Monte Carlo tree search. First-player advantage matters most here.
- **Luck, no hidden information**: Monte Carlo tree search, or expectimax for small games.
- **Hidden information** (secret hands, hidden roles): sample what the bot cannot see. Before each search, deal the unseen cards at random in a way consistent with everything the bot has seen (cards played, cards passed), search each sample, and combine the results. This is often called determinization. It never peeks.
- **Simultaneous moves**: search each player's choice as if made without knowing the others'; combine over many samples.
- **Many players, long games**: a good evaluation function plus a shallow search usually beats a deep search with a poor one.

These are suggestions. Pick what fits the game and say why in the balance report.

## The evaluation function

Score a position for a player from what that player can see: points, resources, position, cards in hand, threats. Tune it by playing bots with different weights against each other in the arena, not by intuition.

## Every power gets used

- Every power in `rules.md` has a bot note: when to use it and what it is worth. Implement it.
- The arena records, per power, how often it actually took effect and how often a bot had the option and declined.
- A power that fires in under about 10% of the games it is in is either weak, badly timed, or ignored by bots. Look at the bot first.

## Bots online

The same bots fill empty seats and take over for a player who left. Online they run on the referee's side and see only their own player view, like everyone else.
