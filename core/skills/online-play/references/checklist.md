# The online checklist

Work through every item. Each ends as **done**, **not needed** (with the reason), or **later** (with what is missing). Copy the final states into `design/online-plan.md`.

The notes assume a host-as-referee setup through a relay; adapt them for a server referee by reading "host" as "server".

## 1. Room codes or invite links, and claiming a seat

- The host creates a room with a short code (5 to 6 characters from an alphabet without look-alikes such as 0/O and 1/I/L), and the interface offers a link containing it.
- A joining player opens the link, picks a name and claims a free seat. The host's game assigns seats; the relay never does.
- Two people claiming the same seat at once: the host decides, and the loser is told plainly.

## 2. Reconnecting, back into the same seat

- Each device keeps a random client id in local storage and sends it on connect. The host maps client ids to seats.
- After a dropped connection or a closed tab, the client reconnects with the same id and the host sends its current player view.
- Reconnect automatically with growing delays (1 s, 2 s, 5 s, 10 s, then every 10 s), and show "reconnecting…" in table talk, not an error code.
- A new tab with the same id replaces the old connection.

## 3. When the host leaves

- The host keeps the full game (seed, options and move list) in its own local storage, so a host who reloads or reconnects resumes the game.
- While the host is away, the others see "waiting for the host" and their moves are not accepted.
- Decide and write down: after how long (and whether) the game is abandoned. Moving the referee to another player is not possible without handing them the hidden information, so DBGC does not do it by default.

## 4. Bots in empty seats, and for a player who left

- The host runs bots for empty seats, using the same bots as the arena, each seeing only its own player view.
- A player gone for longer than an agreed time is replaced by a bot; when they come back, they take the seat back.
- The log says plainly when a bot takes over or hands back.

## 5. Turn timers

- If the brief wants them: the host runs the timer and sends the deadline with each view. Clients only display it.
- When it runs out: a bot plays the move, the turn is passed, or the player is warned, as the plan says.

## 6. Each player receives only their own view

- The host sends each client `playerView(state, thatPlayer)`, never the full state, and never another player's view.
- Check it: connect as a guest, record everything the client receives during a game, and search it for another player's hidden cards. This is the contract's no-leak check, run over the network.

## 7. Moves checked by the referee

- A client sends `{ move }`. The host checks it is from an active player and in `legalMoves` for that player, then applies it.
- An illegal move is refused with a short reason; the client's interface stays as it was.

## 8. Detecting when games disagree

- If clients receive a full view after every move, they cannot drift. Prefer this: views are small.
- If clients update their own copy from move messages instead, the host sends a short fingerprint of each player's view with every update; the client compares its own and asks for a full view on a mismatch, and the mismatch is logged with the seed and move number.

## 9. Refusing a different game version

- Every client sends the game's version on connect. The room records the host's version and refuses any other, with a message in table talk ("This game was updated. Reload to join.").

## 10. Spectators, if wanted

- A spectator receives the spectator view (no secrets at all) and can send nothing.
- Decide whether spectators see moves live or with a delay.
