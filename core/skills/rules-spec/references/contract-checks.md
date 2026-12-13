# Contract checks

Write these as automated tests in the game's own test tool. They run after every rule change, and the prototype, balance and online phases require them to pass. Each check says what to do and what failure looks like.

## The checks

1. **Games finish.** Play 1,000 games with random bots (pick any legal move) at every supported player count. Every game ends within a sensible move limit (set it at about ten times a normal game's length). A game that hits the limit is a softlock or an endless loop: save its seed and moves.
2. **Someone can always act.** At every step of those games, `activePlayers` is non-empty until the game is over, and every active player has at least one legal move (passing counts).
3. **Inactive players cannot act.** For a player who is not active, `legalMoves` is empty, and `apply` with any move refuses.
4. **Illegal moves are refused.** For a sample of states, take a legal move from another state or another player, or alter a legal move's fields, and check that `apply` refuses it without changing the state.
5. **Same seed, same game.** Replay 100 recorded games from their seed and move list. The final state (or its fingerprint) is identical every time.
6. **Different seeds differ.** In a game with luck, 100 seeds give more than one distinct opening. (Catches a seed that is ignored.)
7. **No hidden leaks.** For every player view in a sample of states, the view contains none of: other players' hidden cards or picks, the deck order, the random generator's state. Check by serialising the view and searching it for the hidden values, not by reading the code.
8. **Simultaneous picks stay hidden.** In games with simultaneous choices, a player's pick does not appear in any other player's view until all picks are in.
9. **Views are consistent.** Every legal move for a player can be described using only that player's view (a bot that sees only its view can still choose any of its legal moves).
10. **Moves are data.** Every legal move survives being serialised and read back, and the read-back move is accepted by `apply`.
11. **Logic does not import the interface.** The game-logic module loads and runs a full game in a plain test environment with no screen, no browser and no engine running.

## When a check fails

- Save the seed and the move list in the test as a regression case.
- Fix the rule or the code, then update `design/rules.md` if a rule changed.
- Never weaken a check to make it pass. If a check does not apply (a game with no hidden information skips 7 and 8), write down why in `design/status.md`.

## Performance note

The checks should run in well under a minute. If they don't, the game state is probably being copied on every move; that also makes the balance arena slow. See the speed check in the `balance-arena` skill.
