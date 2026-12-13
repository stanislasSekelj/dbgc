# tune — fix a flagged power

**Command:** `/dbgc:tune [power]`
**Goal:** Bring each flagged seat, power, faction or add-on back inside the balance band without pushing another one out.
**Reads:** `design/balance-report.md`, `design/rules.md`, `design/status.md`.
**Writes:** a change to `design/rules.md` and the game's code, a rerun of the arena, and an updated `design/balance-report.md` with a tuning log entry.
**Skills:** `balance-arena`.

## Steps

1. Take one flagged item (the one named in the command, or the furthest outside the band first).
2. Look at why: its win rate, how often it takes effect, its effect on game length and snowballing. A power that rarely fires needs a different fix from one that fires every turn.
3. Propose one change (a cost, a limit, a number), the smallest that could plausibly work, with the reasoning in one line. If several fit, give two or three options with their trade-offs and let the person choose.
4. With the person's agreement, apply the change to the rules and the code, and rerun the contract checks.
5. Rerun the arena (the speed check can be skipped if nothing else changed).
6. Keep the change only if the item moves inside the band and every other item stays inside. Otherwise revert it, log the attempt, and try the next option.
7. Log every attempt in the report's tuning log: what changed, before and after, kept or reverted.

## Exit check

- [ ] Every flagged item is inside the band, tagged "needs people", or explicitly accepted by the person with a reason.
- [ ] Every attempt, kept or reverted, is in the tuning log.
- [ ] `rules.md` matches the code.
- [ ] The rulebook matches too: its numbers come from the game's data, and any page whose wording changed is rewritten and its plates refilmed.
- [ ] `design/status.md` updated; the next phase is `/dbgc:online` (or whatever was next before tuning).
