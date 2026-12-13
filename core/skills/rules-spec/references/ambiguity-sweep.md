# The ambiguity sweep

Before the rules are done, go through these questions. Every "it depends" or "probably" becomes a numbered rule.

## Timing

- What happens first when two effects trigger at the same moment? Who decides the order?
- Can a player act out of turn? When does the reaction window open and close? Who may respond, and in what order?
- When exactly does a turn end? Can effects happen "at the end of the turn" after the player has stopped acting?
- In simultaneous picks, what happens if two picks conflict (both take the same card or space)?

## Running out

- What happens when the deck, bag or supply is empty? Reshuffle, end the game, or nothing?
- What if a player must pay, discard or place and cannot?
- What if an active player has no legal move? (They must at least be able to pass, or the game must say what happens.)

## Ending

- Every way the game can end, including running out of something and a player leaving.
- Ties: what breaks them, and what happens if the tie-breakers tie too.
- Can a player win on another player's turn?

## Players

- What changes with player count (board size, components, rule exceptions)? Is every supported count covered?
- What happens when a player leaves mid-game: a bot takes over, their pieces are removed, or the game ends?
- Can players make deals? Are deals binding? (Binding deals must be moves in the contract.)

## Information

- For each piece of information: who sees it, and when? Hand size is often public when the cards are not.
- Can a player look at their own discarded cards? Other players' discards?
- Is the order of the discard pile known?

## Powers and add-ons

- For each power: when it can be used, how often, whether it can be refused, whether it stacks with itself or others.
- Do two powers ever contradict each other? Which wins?
- How should a bot use it? (Write a one-line bot note per power.)
- Does it depend on how humans behave (trading, bluffing, alliances)? If so, tag it "needs people".

## Randomness

- List every source of randomness. Each one comes from the seeded generator.
- Is anything random decided before players need to know it (a shuffled deck), and could it leak into a player view?
