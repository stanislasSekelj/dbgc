# Antigravity CLI adapter (draft)

Google replaced Gemini CLI with Antigravity CLI (`agy`) on 18 June 2026. This adapter makes DBGC an Antigravity plugin that shares the same skill files as the Claude Code plugin. Checked against agy 1.5.30 and the docs at antigravity.google/docs (December 2026).

## How it is put together

| File | What it is |
|---|---|
| `.antigravity-plugin/plugin.json` (repository root) | The plugin manifest. Its `skills` field reads `core/skills/` as it is, plus the command skills below. |
| `adapters/antigravity/build.mjs` | Generates the two items below from `core/`. The command mapping is the `COMMANDS` table at the top. |
| `adapters/antigravity/skills/dbgc-*/` | Generated: one skill per DBGC command, with its phase text and templates inline. |
| `agents/fresh-eyes.md` (repository root) | Generated: the screenshot-only reviewer, from `fresh-eyes.source.md` with the slop list inlined. It may only read files and cannot run commands. |

Why it is shaped this way:

- **Commands are skills.** Antigravity loads no custom command files from a plugin; a skill is called with `/<skill name>`. So the commands are skills named `dbgc-create`, `dbgc-rules` and so on. They are not marked `disable-model-invocation`: in agy 1.5.30 that flag hides a skill completely, and `/dbgc-create` then does nothing. In Antigravity you type `/dbgc-create`, where Claude Code has `/dbgc:create`.
- **No path variable in skill text.** Antigravity offers the plugin's own folder as a variable only to MCP servers, so a command skill cannot point into `core/`. Each one carries its phase text and templates inline, so one read gives the model the whole step.
- **The plugin root is the repository root,** as for Claude Code, because the shared skills live in `core/`. Plugin agents load only from `agents/` at the plugin root, which is why that one folder sits at the top. Claude Code ignores it: its manifest names its own agent file.

`core/` stays the single source. After changing anything in `core/`, run `node adapters/antigravity/build.mjs` and commit the result; `--check` fails if the generated files are stale.

## Install

From GitHub, one command:

```sh
agy plugin install https://github.com/stanislasSekelj/dbgc
```

From a local clone: `agy plugin install <path to the clone>` (this copies the folder, so reinstall after changes). To check the plugin: `agy plugin validate .` from the repository root.

Then, in a fresh folder for a game, start `agy` and type `/dbgc-create`.

## Known gaps

- `agy plugin validate` warns that `AGENTS.md` is not loaded by the plugin. That is expected: AGENTS.md is for agents working inside this repository, and the plugin's skills carry everything a game project needs.
- The fresh-eyes agent's tool list uses `read_file`, the one tool name the docs show. Whether it can open image files has not been checked.
- No logo yet.
