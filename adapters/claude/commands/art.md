---
description: "Build the game's look and a table you can read, the rulebook inside the game, the person's first game, and the sound lab"
---
You are running the DBGC `art` step for the game in the current project.

1. Read `${CLAUDE_PLUGIN_ROOT}/core/phases/art.md` and follow it. It gives the goal, the files to read, the file to write and the exit check.
2. DBGC paths such as `core/templates/…` and `core/skills/…` are inside `${CLAUDE_PLUGIN_ROOT}`. The game's own design files live in `design/` in the current project; create that folder if it is missing.
3. When the phase names a skill (`rules-spec`, `balance-arena`, `art-direction`, `rulebook`, `sound-lab`, `online-play`), use the DBGC skill of that name and load its reference files only when the step needs them.
4. Never make a commit, push, create a repository or deploy anything public without the person's clear yes.
5. For the fresh-eyes reviews, use the `fresh-eyes` agent from this plugin, never with code or other context. For the look: only the screenshot file paths and the path of `design/art-bible.md`. For the rulebook check: only the rulebook page screenshots and a questions file, with a new agent each time.

What the person typed after the command: $ARGUMENTS
