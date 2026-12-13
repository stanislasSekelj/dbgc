# The headless contract in detail

DBGC asks for behaviour, never for a library or a file layout. Any language works. The sketches below are pseudocode; translate them to the game's stack.

## The five operations

```
start(playerCount, options, seed)        -> state
activePlayers(state)                     -> [player]          empty only when the game is over
legalMoves(state, player)                -> [move]            empty for a player who is not active
apply(state, player, move)               -> state             refuses an illegal move with an error
playerView(state, player)                -> view              safe to send to that player
```

Useful extras (not required, but every DBGC phase benefits):

```
isOver(state)        -> bool
result(state)        -> winners, scores, and why the game ended
fingerprint(state)   -> short hash, used online to detect two games that disagree
describe(move)       -> one line in plain words, for logs, the text interface and replays
```

## Why "who may act", not "whose turn"

`activePlayers` returns a list because many games are not one-player-at-a-time:

- **Simultaneous picks.** Everyone chooses a card at once, then all are revealed. Every player is active. Each player's pick is recorded but stays hidden in every other player's view until everyone has chosen.
- **Reaction windows.** After a move, other players may respond out of turn (block, challenge, counter). They become active, and one of their legal moves is "pass". The window closes when everyone has responded or passed.
- **Turn-based.** The usual case: one active player.

A bot or a network client never asks "is it my turn?". It asks "am I active, and what may I do?".

## Moves

- A move is plain data (a small object or record), never a function or a reference into the state. It must survive being sent over the network and written to a file.
- `legalMoves` lists every distinct move. If there are too many to list (placing anywhere on a large board), list them in steps: choose the piece, then choose the place. Each step is a move.
- Passing, ending the turn and declining a reaction are moves too, so a bot can choose them.
- `apply` checks legality itself. Online, the referee never trusts the sender.

## State and randomness

- The state holds the random generator's internal state. Drawing a card or rolling a die advances it. The same seed and the same moves always give the same game.
- `apply` returns a new state, or changes the state in place and is undoable. Pick one and say which in the rules spec. Bots that search need cheap copies or cheap undo; see the `balance-arena` skill.
- Shuffled decks are shuffled from the seed at the moment of shuffling, not ahead of time in a way that leaks into player views.

## Player views

- A player view contains only what that player may see: their own hand, public information, the number of cards in other hands, not their faces.
- Hidden simultaneous picks show as "chosen" until revealed.
- The view must never include the random generator's state, the deck order, or other players' secrets, even in a field the interface ignores. The interface and the network both receive the view, never the full state.
- A spectator view (no secrets at all) is the same function with no player.

## Replays and bug reports

A seed, the options and the list of (player, move) pairs reproduce a game exactly. Store that for every bug report, and turn each reported bug into a test that replays it.
