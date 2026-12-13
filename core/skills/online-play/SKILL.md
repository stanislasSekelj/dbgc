---
name: online-play
description: Make a board game playable online with friends on different networks: pick the setup with a short decision tree, work through a checklist of problems people usually discover too late (reconnects, the host leaving, bots in empty seats, hidden information, version mismatch), and deploy a WebSocket relay with rooms on Cloudflare Workers' free tier. Use when adding multiplayer, rooms, invite links, reconnection or hosting to a game.
---

# Online play

Two or three questions pick the setup. A checklist covers what people usually discover too late. A hosting recipe does the rest.

This skill needs the headless contract (see the `rules-spec` skill). Online, a move is a small message, the referee checks it with `legalMoves`, and each player receives only their `playerView`.

## Steps

1. **Pick the setup** with the decision tree: [references/decision-tree.md](references/decision-tree.md). Write the result and the reasons into `design/online-plan.md` (template: `core/templates/online-plan.md`).
2. **Say plainly who could peek.** With a host player as referee, that player's device holds every hidden card and could in principle peek. That is fine among friends, and the online plan says so in one sentence.
3. **Pick the hosting recipe.** There is one recipe today: a WebSocket relay with rooms on Cloudflare Workers' free tier, for the default browser stack: [references/recipe-cloudflare-relay.md](references/recipe-cloudflare-relay.md). For other stacks, say that no recipe exists yet, and plan from the checklist alone. Recipes for a small "server decides" server, Godot and Unity are planned.
4. **Work through the checklist**: [references/checklist.md](references/checklist.md). Every item ends as done, not needed (with the reason), or later.
5. **Test** with two clients locally, then across two networks (a phone on mobile data works), including one dropped connection and reconnect.

## What DBGC does not recommend

- **Peer-to-peer with no relay.** Direct connections between home networks often fail without a relay or a relay-like service, and the failures are hard for players to understand.
- **Trusting the sender.** Every move is checked by the referee with `legalMoves`, even from a friend's client.
- **Sending the full state.** Each client receives only its player's view, never the full state, even if the interface ignores the extra fields.
