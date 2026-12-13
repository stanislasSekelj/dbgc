---
description: "Start a new board game: a short interview that writes design/game-brief.md"
argument-hint: "[one-line pitch, optional]"
---
You are running the DBGC `create` step for the game in the current project.

1. Read `${CLAUDE_PLUGIN_ROOT}/core/phases/create.md` and follow it. It gives the goal, the files to read, the file to write and the exit check.
2. DBGC paths such as `core/templates/…` and `core/skills/…` are inside `${CLAUDE_PLUGIN_ROOT}`. The game's own design files live in `design/` in the current project; create that folder if it is missing.
3. When the phase names a skill (`rules-spec`, `balance-arena`, `art-direction`, `rulebook`, `sound-lab`, `online-play`), use the DBGC skill of that name and load its reference files only when the step needs them.
4. Never make a commit, push, create a repository or deploy anything public without the person's clear yes.
5. Ask the interview questions with the AskUserQuestion tool, one round (3 to 5 questions) per call, and always offer a "Pick for me" option. If that tool is not available, ask in a numbered list and wait for the answers.

What the person typed after the command: $ARGUMENTS
