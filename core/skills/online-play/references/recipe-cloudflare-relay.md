# Recipe: a WebSocket relay with rooms on Cloudflare Workers (free tier)

For the default browser stack, with the host as referee. The relay knows nothing about the game: it creates rooms, remembers who the host is, checks the game version, and passes messages between the host and the other players.

Status: **draft, not yet deployed by DBGC.** The code below follows Cloudflare's documentation as of December 2026. Run it locally with `npx wrangler dev` and test before relying on it.

## How it fits together

```
browser (host)  ─┐                         ┌─ runs the game: start, legalMoves, apply, playerView
browser (guest) ─┼─ WebSocket ─ Worker ─ Room (one Durable Object per room code)
browser (guest) ─┘
```

- The **Worker** checks the request and forwards it to the room's Durable Object, found by the room code.
- The **Room** (a Durable Object) holds the room's WebSockets. It uses the WebSocket Hibernation API, so an idle room costs no duration.
- **Guests** may send only to the host. The **host** may send to one guest or to everyone.

## Free-tier limits (checked December 2026)

From Cloudflare's pricing and limits pages; check them again before relying on them:

- Durable Objects are available on the Workers Free plan, **only with the SQLite storage backend**.
- Workers: 100,000 requests per day; 10 ms of CPU time per request.
- Durable Objects: 100,000 requests per day; 13,000 GB-s of duration per day; 5 GB of storage. Limits reset at 00:00 UTC.
- Each WebSocket connection costs one request. Incoming WebSocket messages count at 20 messages per request; outgoing messages are free.
- A room using the Hibernation API is not charged duration while idle.

Rough scale: one move is a few incoming messages (the guest's move, then the host's view per player), so even a long game uses only a few hundred requests' worth. A group of friends will not come near the daily limits. Past the limits, requests fail until the next reset.

Pages: <https://developers.cloudflare.com/durable-objects/platform/pricing/>, <https://developers.cloudflare.com/durable-objects/platform/limits/>, <https://developers.cloudflare.com/workers/platform/limits/>.

## Set up

```sh
npm create cloudflare@latest -- relay      # choose: "Worker + Durable Objects", TypeScript
cd relay
```

Replace the generated source with the code below, and make the config bind the `Room` class. If the starter generated a config with an `exports` block for the Durable Object class, keep that form and point it at `Room`; otherwise use:

```jsonc
// wrangler.jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "game-relay",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-01",            // use the date the starter generated
  "durable_objects": {
    "bindings": [{ "name": "ROOMS", "class_name": "Room" }]
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["Room"] }]
}
```

Run locally with `npx wrangler dev`. Deploy with **`npx wrangler deploy`** (it asks the person to log in to Cloudflare the first time; the person does that themselves).

## The relay

```ts
// src/index.ts
import { DurableObject } from "cloudflare:workers";

interface Env {
  ROOMS: DurableObjectNamespace<Room>;
}

type Seat = { client: string; host: boolean };

const ROOM = /^\/room\/([A-Za-z0-9]{4,8})$/;
const CLIENT = /^[A-Za-z0-9_-]{8,64}$/;
const MAX_MESSAGE = 64 * 1024;

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const room = url.pathname.match(ROOM);
    if (!room) return new Response("Not found", { status: 404 });
    if (request.headers.get("Upgrade") !== "websocket") {
      return new Response("Expected a WebSocket", { status: 426 });
    }
    // Check the request here, so bad requests never reach (or bill) the room.
    const client = url.searchParams.get("client") ?? "";
    const version = url.searchParams.get("v") ?? "";
    if (!CLIENT.test(client) || !version || version.length > 64) {
      return new Response("Bad request", { status: 400 });
    }
    return env.ROOMS.getByName(room[1].toUpperCase()).fetch(request);
  },
};

export class Room extends DurableObject<Env> {
  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);
    const client = url.searchParams.get("client")!;
    const version = url.searchParams.get("v")!;
    const creating = url.searchParams.get("create") === "1";

    const [clientSide, server] = Object.values(new WebSocketPair());
    this.ctx.acceptWebSocket(server);

    let host = await this.ctx.storage.get<string>("host");
    let roomVersion = await this.ctx.storage.get<string>("version");

    if (creating && host && host !== client) return this.refuse(server, clientSide, "taken");
    if (!creating && !host) return this.refuse(server, clientSide, "no-such-room");
    if (!host) {
      host = client;
      roomVersion = version;
      await this.ctx.storage.put({ host, version });
    }
    if (version !== roomVersion) return this.refuse(server, clientSide, "version", roomVersion);

    const me: Seat = { client, host: client === host };
    server.serializeAttachment(me);

    // A reconnect from a new tab replaces the old connection.
    for (const ws of this.ctx.getWebSockets()) {
      if (ws !== server && this.seat(ws)?.client === client) ws.close(4002, "replaced");
    }

    const present = this.ctx.getWebSockets().map((ws) => this.seat(ws)?.client).filter(Boolean);
    server.send(JSON.stringify({ type: "welcome", you: client, host, present }));
    this.broadcast({ type: "joined", client }, client);
    return new Response(null, { status: 101, webSocket: clientSide });
  }

  async webSocketMessage(ws: WebSocket, raw: string | ArrayBuffer) {
    const me = this.seat(ws);
    if (!me || typeof raw !== "string" || raw.length > MAX_MESSAGE) return;
    let msg: { to?: string; data?: unknown };
    try {
      msg = JSON.parse(raw);
    } catch {
      return;
    }
    const out = JSON.stringify({ type: "msg", from: me.client, data: msg.data });
    for (const other of this.ctx.getWebSockets()) {
      const them = this.seat(other);
      if (!them || them.client === me.client) continue;
      // Guests reach only the host. The host reaches one client, or "all".
      const allowed = me.host ? msg.to === "all" || msg.to === them.client : them.host;
      if (allowed) other.send(out);
    }
  }

  async webSocketClose(ws: WebSocket, code: number, reason: string) {
    const me = this.seat(ws);
    try {
      ws.close(code >= 1000 && code < 5000 && ![1004, 1005, 1006, 1015].includes(code) ? code : 1000, reason);
    } catch {}
    if (!me) return;
    // Stay quiet if the same client already has a newer connection.
    const stillHere = this.ctx.getWebSockets().some((o) => o !== ws && this.seat(o)?.client === me.client);
    if (!stillHere) this.broadcast({ type: me.host ? "host-left" : "left", client: me.client }, me.client);
  }

  private seat(ws: WebSocket): Seat | null {
    return (ws.deserializeAttachment() as Seat | null) ?? null;
  }

  private broadcast(event: object, except?: string) {
    const text = JSON.stringify(event);
    for (const ws of this.ctx.getWebSockets()) {
      const s = this.seat(ws);
      if (s && s.client !== except) {
        try {
          ws.send(text);
        } catch {}
      }
    }
  }

  private refuse(server: WebSocket, clientSide: WebSocket, reason: string, need?: string) {
    server.send(JSON.stringify({ type: "refused", reason, need }));
    server.close(4001, reason);
    return new Response(null, { status: 101, webSocket: clientSide });
  }
}
```

## The messages

| From | Message | Meaning |
|---|---|---|
| relay | `{type:"welcome", you, host, present}` | Connected. `present` lists the client ids online now. |
| relay | `{type:"joined", client}` / `{type:"left", client}` | Someone connected or disconnected. |
| relay | `{type:"host-left", client}` | The host disconnected: show "waiting for the host". |
| relay | `{type:"refused", reason, need}` | `taken` (room code in use), `no-such-room`, or `version` (`need` is the room's version). |
| relay | `{type:"msg", from, data}` | A message from another client. |
| client | `{to:"host", data}` | A guest's message (a seat claim, a move). Guests can only reach the host. |
| host | `{to:"<client id>" \| "all", data}` | The host's message (a player view, a refusal, the lobby). |

The `data` is the game's own: for example `{kind:"move", move}` from a guest, and `{kind:"view", view, fingerprint, deadline}` from the host.

## The client side, in outline

```
connect(roomCode, create):
  clientId = localStorage clientId, or a new random one saved there
  ws = new WebSocket(`wss://<relay>/room/${roomCode}?client=${clientId}&v=${GAME_VERSION}` + (create ? "&create=1" : ""))
  on close: reconnect after 1 s, 2 s, 5 s, 10 s, then every 10 s; show "reconnecting…"

host:
  keep { seed, options, moves, seats } in localStorage after every move, so a reload resumes the game
  on "joined": if the client owns a seat, send it its player view; otherwise send the lobby
  on msg {kind:"claim", seat}: assign it if free, then send the lobby to "all"
  on msg {kind:"move", move} from a client:
     player = seats[client]; check player is active and move is in legalMoves(state, player)
     if not: send {kind:"refused", reason} to that client
     else: state = apply(state, player, move); save; send each seated client its own playerView
  run bots for empty or abandoned seats, each from its own playerView

guest:
  on msg {kind:"view"}: show it; legal moves for this player are part of the view the host sends
  on "host-left": show "waiting for the host"; on the host's next view, carry on
```

The host is also a player: its own interface reads `playerView(state, hostPlayer)`, never the full state, so the host's screen shows no more than anyone else's.

## Known gaps in this draft

- Rooms are never cleaned up. The storage per room is two short strings, so this is harmless at friends scale; add an alarm-based cleanup later.
- No rate limit per client. Add one if the relay is ever public beyond friends.
- Not yet tested on a real deployment by DBGC.
