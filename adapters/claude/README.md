# Claude Code adapter

The Claude Code plugin is made of:

- `commands/`: the nine `/dbgc:*` commands. Each is a thin wrapper that tells Claude to read the matching file in `core/phases/` and follow it.
- `agents/fresh-eyes.md`: the reviewer sub-agent for the art phase. It can only read files (no writing, no shell, no web), and its instructions limit it to screenshots, the art bible and the slop list.

## Why the plugin manifest is at the repository root

The manifest is `.claude-plugin/plugin.json` at the top of the repository, not in this folder. Claude Code copies only a plugin's own folder when it installs it, and it refuses paths with `..`. The commands need `core/phases/`, `core/templates/` and `core/skills/`, so the plugin root has to be the repository root. The manifest then points into this folder:

```json
"commands": "./adapters/claude/commands/",
"agents":   ["./adapters/claude/agents/fresh-eyes.md"],
"skills":   "./core/skills/"
```

`.claude-plugin/marketplace.json` lists the same root as the one plugin, so the repository is also its own marketplace.

## Skill names

The skills are called `rules-spec`, `balance-arena`, `art-direction`, `rulebook`, `sound-lab` and `online-play`. In Claude Code, a plugin's skills can also be called like commands (`/dbgc:<skill>`), so a skill named `rules` would clash with the `/dbgc:rules` command.

## Try it locally

From the repository root:

```sh
claude plugin validate .
claude --plugin-dir .
```

Then, in a fresh folder for a game, run `/dbgc:create`. After editing any DBGC file, `/reload-plugins` picks up the change.
