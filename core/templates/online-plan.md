# Online plan: <game name>

_Written by `/dbgc:online`. Method: the `online-play` skill._

## Setup

- **In one line:** <for example: host as referee, through a WebSocket relay on Cloudflare Workers>
- Where the players are: <answer> — because <…>
- Who is playing: <answer> — because <…>
- Interface stack: <answer> — recipe: <Cloudflare Workers relay | none yet>

**Who could peek:** <for host as referee: "The host's device holds every hidden card and could in principle peek. That is fine among friends." | for a server referee: "No player's device holds hidden information.">

## Hosting

- Recipe: <name>
- Free-tier limits (checked <date>): <…>
- Deploy with: `<one command>`
- Relay address: <URL, once deployed>
- Game version sent on connect: <where it comes from>

## Checklist

| # | Item | State | Notes |
|---|---|---|---|
| 1 | Room codes or invite links, and claiming a seat | <done / not needed / later> | <…> |
| 2 | Reconnecting into the same seat | | |
| 3 | When the host leaves | | |
| 4 | Bots in empty seats, and for a player who left | | |
| 5 | Turn timers | | |
| 6 | Each player receives only their own view | | |
| 7 | Moves checked by the referee | | |
| 8 | Detecting when games disagree | | |
| 9 | Refusing a different game version | | |
| 10 | Spectators | | |

## Tests

| Date | Test | Result |
|---|---|---|
| <date> | Two clients locally, full game | <…> |
| <date> | Two networks, full game, one reconnect | <…> |
| <date> | Guest's received messages searched for hidden information | <…> |
