---
description: "Fix a flagged power from the balance report, rerun the arena, keep the change only if it works"
argument-hint: "[power name, optional]"
---
You are running the DBGC `tune` step for the game in the current project.

1. Read `${CLAUDE_PLUGIN_ROOT}/core/phases/tune.md` and follow it. It gives the goal, the files to read, the file to write and the exit check.
2. DBGC paths such as `core/templates/…` and `core/skills/…` are inside `${CLAUDE_PLUGIN_ROOT}`. The game's own design files live in `design/` in the current project; create that folder if it is missing.
3. When the phase names a skill (`rules-spec`, `balance-arena`, `art-direction`, `rulebook`, `sound-lab`, `online-play`), use the DBGC skill of that name and load its reference files only when the step needs them.
4. Never make a commit, push, create a repository or deploy anything public without the person's clear yes.

What the person typed after the command: $ARGUMENTS
