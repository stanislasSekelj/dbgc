# The decision tree

Ask these in order. Stop as soon as the setup is clear. Each answer goes into `design/online-plan.md` with its reason.

## Question 1: where are the players?

- **All at one device** (same device, pass-the-device) → **No network.** The online phase only adds a "hand-over" screen between turns that hides the previous player's view. Stop here.
- **On the same network, or anywhere on the internet** → go on. Treat "same network" as "internet": the same setup works for both, and local-network discovery adds problems without removing any.

## Question 2: who is playing?

- **Friends and family, people who trust each other** → **Host as referee, through a relay.** One player's device (the host, usually whoever created the room) runs the game and checks every move. The others send moves and receive their own player view. A relay server passes messages between them, because direct connections often fail. The host's device holds every hidden card and could in principle peek; say so plainly in the plan.
- **Strangers, or anything competitive** → **Server as referee.** The game runs on a server; no player's device holds hidden information. This needs a small "server decides" server. **No DBGC recipe exists yet**: plan from the checklist alone and tell the person this is more work. (For a game written in JavaScript or TypeScript, the relay recipe's room object can run the game itself; this is the likely shape of the future recipe.)

## Question 3: what stack is the interface?

- **Browser (the default stack)** → the Cloudflare Workers relay recipe.
- **Godot, Unity or another engine** → no recipe yet. Both engines can open WebSocket connections, so the same relay can serve them, but it has not been tested by DBGC. Plan from the checklist, and record the gap in the plan.
- **Native apps, other** → no recipe yet; plan from the checklist.

## Then ask, only if the brief did not settle it

- Should bots fill empty seats, and take over for a player who left?
- Is there a turn timer? What happens when it runs out (a bot moves, the turn is passed, or the player is warned)?
- Are spectators wanted?

## Writing it down

In `online-plan.md`, write:
- the setup in one line ("Host as referee, through a WebSocket relay on Cloudflare Workers");
- the reason for each answer;
- the sentence about who could peek;
- the hosting recipe, its free-tier limits, and the one command to deploy;
- the checklist with each item's state.
