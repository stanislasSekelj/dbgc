# Phase 6 — online: play over the network

**Command:** `/dbgc:online`
**Goal:** Friends on different networks finish a game together, including a reconnect, without the person researching networking.
**Reads:** `design/game-brief.md` (modes, bots in empty seats), `design/rules.md`, `design/status.md`.
**Writes:** the networking code, the hosting setup, and `design/online-plan.md` (from `core/templates/online-plan.md`).
**Skills:** `online-play`.

## Steps

1. Walk the decision tree in the `online-play` skill with the person (two or three questions). Write the chosen setup and the reasons into `online-plan.md`, including the plain sentence about who could peek at hidden cards.
2. Pick the hosting recipe. The first and only recipe today is a WebSocket relay with rooms on Cloudflare Workers' free tier. For another stack, say plainly that no recipe exists yet, and plan from the checklist alone.
3. Work through the checklist item by item. Each item ends as done, not needed (with the reason), or later.
4. Moves travel as small messages, are checked by the referee with the legal-moves operation, and each player receives only their own player view.
5. Test locally with two browser windows (or two clients), then across two networks (a phone on mobile data works). Drop one connection mid-game and reconnect into the same seat.

## Exit check

- [ ] `design/online-plan.md` records the setup, the reasons and every checklist item's state.
- [ ] A full game finished across two different networks, including one reconnect.
- [ ] A player never receives another player's hidden information (checked by reading what one client receives).
- [ ] Clients with a different game version are refused with a clear message.
- [ ] `design/status.md`: phase 6 done, next is `/dbgc:ship`.
