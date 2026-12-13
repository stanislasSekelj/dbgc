# DBGC — Digital Boardgame Creator

DBGC is a set of skills and commands for AI coding agents (Claude Code first, Antigravity CLI next) that takes you from a board game idea to a good-looking, balanced game you can play online with friends.

It does not generate a fixed project. It interviews you, writes down what your game is, and then gives the agent expert help in the three places where hobby game projects usually stall:

1. **It looks good without 100 rounds of feedback.** The agent settles an art direction before building, then checks its own screenshots against a list of known AI-slop patterns, and a fresh reviewer checks them again, before you see anything.
2. **No power or add-on wins far more than its fair share of games.** Bots play thousands of games headless, and every power, faction or add-on gets a measured win rate with a margin of error.
3. **Online play works without hours of research.** A short decision tree picks the setup, a checklist covers what people usually discover too late, and a hosting recipe does the rest.

Any kind of game (cards, tiles, abstract strategy, asymmetric factions), in any language or engine. When you have no preference, DBGC suggests TypeScript in the browser with a serverless relay, but it is only a suggestion.

## Install (Claude Code)

One command, in your terminal (Claude Code 2.1.292 or later):

```sh
claude plugin install dbgc --marketplace stanislasSekelj/dbgc
```

Inside a Claude Code session, the same thing in two steps is `/plugin marketplace add stanislasSekelj/dbgc`, then `/plugin install dbgc@dbgc`.

Either way, DBGC's marketplace is added to your user settings, even with `--scope project`. To try DBGC without installing anything, clone this repository and start Claude Code in your game's folder with `claude --plugin-dir <path to the clone>`.

## Your first game

Make an empty folder for your game, open Claude Code there, and run:

```
/dbgc:create
```

Answer a few short rounds of questions (any question accepts "pick for me"). Then run `/dbgc:rules`, `/dbgc:prototype` and `/dbgc:art`. The agent builds the rules engine and plays it against bots first, so rule bugs are caught before you see anything. Your first game is already a good-looking one, with a table you can read at a glance and a rulebook inside the game, so you can play it without knowing the rules by heart, and have fun building on it.

## The commands

| Command | What it does | Writes |
|---|---|---|
| `/dbgc:create` | The interview | `design/game-brief.md` |
| `/dbgc:rules` | Rules with nothing left open | `design/rules.md` |
| `/dbgc:prototype` | The rules engine, headless, played by the agent and bots | the game's code |
| `/dbgc:art` | The look, a readable table, the rulebook, your first game, the sound lab | the interface, the rulebook, `design/art-bible.md` |
| `/dbgc:balance` | Bots that play to win, and the arena | `design/balance-report.md` |
| `/dbgc:online` | Rooms, reconnects, bots in empty seats, hosting | `design/online-plan.md` |
| `/dbgc:ship` | Deploy, README, licences | a link to send your friends |
| `/dbgc:status` | What is done and what is next | `design/status.md` |
| `/dbgc:tune` | Fix a flagged power and rerun the arena | updates the report |

Files are the memory: every step writes into your game's `design/` folder, so the next session, days later, picks up where you left off.

## The one hard rule

Your game must run without its interface. It exposes five operations, in any language: **start from a seed**, **active players**, **legal moves per player**, **apply a player's move**, and **player view**. That is what lets bots play, balance be measured, moves travel over the network, and any game be replayed from its seed. DBGC checks it before moving on.

## Your game is yours

You choose how close the rules stay to whatever inspired them. Whatever you choose, the game gets its own name, theme, component names, art and rule text, so it is safe to publish. DBGC suggests MIT for your game's code and CC BY 4.0 for its art, sound and rules text; you decide.

## Antigravity CLI (draft)

Google's Antigravity CLI (`agy`), which replaced Gemini CLI, uses the same skill files. One command:

```sh
agy plugin install https://github.com/stanislasSekelj/dbgc
```

Then type `/dbgc-create` in a fresh folder (Antigravity has no `:` in command names, so every command is `/dbgc-<name>`). See [adapters/antigravity/README.md](adapters/antigravity/README.md). Other agents can follow [AGENTS.md](AGENTS.md) by hand.

## What is in this repository

```
core/
  phases/      one file per command: goal, inputs, output file, exit check
  skills/      rules-spec, balance-arena, art-direction, rulebook, sound-lab, online-play
  templates/   game-brief, rules, art-bible, balance-report, online-plan, status, sound-settings.json
  examples/    small reference snippets in several stacks (coming)
adapters/
  claude/      the /dbgc:* commands and the fresh-eyes reviewer agent
  antigravity/ build script and generated command skills for Antigravity CLI
.claude-plugin/       Claude Code plugin and marketplace manifests
.antigravity-plugin/  Antigravity plugin manifest (both plugin roots are this repository)
agents/        Antigravity's reviewer agent (generated)
AGENTS.md      the phases for any other agent
```

## Status

First draft (0.1.0). Not yet proven on a real game: DBGC will be tested by building three very different games with it, from the interview to online play. See "Open questions" below.

### Open questions

- **Command names differ between agents.** Claude Code has `/dbgc:create`; Antigravity has `/dbgc-create`, because its commands are skills and plugin skills get no `dbgc:` prefix. Not tested yet: whether Antigravity would add a prefix by itself.

## Licence

MIT. See [LICENSE](LICENSE).
