# AGENTS.md

Instructions for AI coding agents. There are two cases: you are helping someone make a game with DBGC, or you are changing DBGC itself.

## Helping someone make a game

DBGC takes a person from a board game idea to a good-looking, balanced game they can play online with friends. If your agent has no DBGC plugin or extension, follow the files by hand.

### The phases

Run them in order. Each one is a file in `core/phases/` that gives the goal, the files to read, the file to write in the game's `design/` folder, and an exit check. Do not move on until the exit check passes.

| # | Phase file | Writes | Skill |
|---|---|---|---|
| 1 | `core/phases/create.md` | `design/game-brief.md`, `design/status.md` | — |
| 2 | `core/phases/rules.md` | `design/rules.md` | `rules-spec` |
| 3 | `core/phases/prototype.md` | the game's code (headless) | `rules-spec` |
| 4 | `core/phases/art.md` | the interface, the rulebook, `design/art-bible.md`, `design/sound-lab.html` | `art-direction`, `rulebook`, `sound-lab` |
| 5 | `core/phases/balance.md` | `design/balance-report.md` | `balance-arena` |
| 6 | `core/phases/online.md` | `design/online-plan.md` | `online-play` |
| 7 | `core/phases/ship.md` | README, link | `rulebook` |
| any | `core/phases/status.md` | `design/status.md` | — |
| any | `core/phases/tune.md` | updates rules and the report | `balance-arena` |

Templates for every design file are in `core/templates/`. Skills are in `core/skills/<name>/SKILL.md`; read a skill's reference files only when the step needs them.

### Rules that always apply

- **Files are the memory.** Start every session by reading `design/status.md` and the other files in `design/`. Write decisions into those files, not only into the chat.
- **The one hard rule:** the game runs without its interface, through five operations (start from a seed, active players, legal moves per player, apply a player's move, player view). All randomness comes from the seed. See `core/skills/rules-spec/`.
- **Any game, any stack.** Never push a kind of game or a tech stack. TypeScript in the browser is a suggestion only, when the person has no preference.
- **The first game is a real one.** The person's first game already looks good, reads clearly and has its rulebook. Rule bugs are caught before that, headless, by the agent and the bots, not by the person on a plain screen.
- **You iterate, not the person.** Self-review against the checklists and your own screenshots before showing anything.
- **Measured, not guessed.** Balance claims come with a game count and a margin of error.
- **The game's own identity.** Its name, theme, component names, art and rule text are its own, never the inspiration's.
- **Ask before anything public.** No commit, push, new repository or public deploy without the person's clear yes.
- **"Pick for me"** is always a valid answer: state your pick and the reason in one line.

## Changing DBGC itself

- `core/` is the single source. The adapters are thin: `adapters/claude/commands/*.md` point at `core/phases/`, and the Antigravity adapter is built from `core/` by `node adapters/antigravity/build.mjs`. After changing anything in `core/`, run that build and commit the regenerated `adapters/antigravity/skills/` and `agents/fresh-eyes.md`.
- Skills use the Agent Skills format: a folder with a `SKILL.md` that has `name` (matching the folder) and `description` frontmatter, and nothing else in the frontmatter, so the same file works in Claude Code and Antigravity CLI. Keep `SKILL.md` short; put detail in `references/` and link to it.
- Skill names must not match a command name (`create`, `rules`, `prototype`, `balance`, `art`, `online`, `ship`, `status`, `tune`): in Claude Code a plugin's skills are also invocable as `/dbgc:<name>`.
- **Methods over examples.** Teach how to choose. A list of example names, materials or palettes becomes the next generation's default; where an example is needed, show the shape of an answer and say not to reuse it.
- Plain words. Short sentences. No jargon where a plain word works.
- Examples in any stack are marked as examples, never as the way to do it.
- Do not copy code, names or art from any existing game, including games made with DBGC.
- Check both plugins from the repository root: `claude plugin validate .` and `agy plugin validate .`.
- Settled decisions (the balance band, the hosting recipe, the reviewer, sound, licences, phase order) come from the design document's Decisions table. Do not change them in a skill without that table changing first.
