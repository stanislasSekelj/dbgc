# status — where the game stands

**Command:** `/dbgc:status`
**Goal:** Say in a few lines what is done, what is out of date, and the next command to run. Can be run at any time.
**Reads:** `design/status.md`, and the dates of the other files in `design/`.
**Writes:** `design/status.md` only when it is missing or out of date.

## Steps

1. If there is no `design/` folder, say so and suggest `/dbgc:create`.
2. Read `design/status.md`. If it is missing but other design files exist, rebuild it from them (from `core/templates/status.md`) and say you did.
3. Check for staleness:
   - `rules.md` changed after `balance-report.md` → the balance report is out of date; the arena must be rerun.
   - `rules.md` changed after the last contract check → rerun the checks.
   - `sound-settings.json` is newer than the last applied settings → offer to apply it.
4. Reply in this shape, and nothing longer:

```
Done: create, rules, prototype, art (first playable on 2026-12-14)
Out of date: balance report (rules changed since)
Next: /dbgc:balance — rerun the arena after the rule change
Open questions: 2 (in game-brief.md)
```

Never estimate how many sessions are left. Show what is done and what is next.
