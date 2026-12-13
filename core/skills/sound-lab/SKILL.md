---
name: sound-lab
description: Give a game sound effects generated in code, and a sound-lab.html page where the person tunes each sound by ear with sliders, compares it with the game version, and exports their choices as sound-settings.json (and WAV files, 3 to 5 variants per sound, for engines). Use when adding, changing or tuning game sounds or music, building a sound lab, applying sound-settings.json, or exporting sounds for Godot, Unity or another engine.
---

# The sound lab

People describe sounds badly in words. The sound lab lets the person tune the game's sounds by ear and hand the result to the agent as a file.

## Decisions this skill follows

- **Effects are generated in code** (synthesis: oscillators, noise, filters, envelopes), so every sound has settings that can be tuned.
- **Music** comes from public-domain or CC0 loops, with the source and licence recorded.
- **One source of sounds.** The game's sound list lives in one file. The game and the lab both read it, so the lab never drifts from the game.
- **Outside the browser,** the lab renders each sound to WAV, 3 to 5 variants per sound, and engines import those files.

## What to build

1. **The sound list**: one file in the game's code with every sound: id, name, when it plays, its settings with ranges and defaults. Format: [references/sound-list-format.md](references/sound-list-format.md).
2. **The synth code** that plays a sound from its settings. The game and the lab call the same code.
3. **`design/sound-lab.html`**: one self-contained page. Full spec: [references/lab-spec.md](references/lab-spec.md).
4. **WAV export**, when the game runs outside the browser or the person wants files: [references/wav-export.md](references/wav-export.md).

Rebuild the lab whenever a sound is added or changed. A lab that lists a sound the game no longer has, or misses a new one, is a bug.

## Applying the person's settings

The person exports `sound-settings.json` (format: `core/templates/sound-settings.json`, schema: `core/templates/sound-settings.schema.json`) and drops it into `design/` or pastes it.

1. Check the lab version and the format version.
2. Check every sound id against the sound list. Unknown ids: list them, apply nothing for them.
3. Check every value against its range. Out of range: list them, clamp only if the person agrees.
4. Apply the rest as the new defaults in the sound list.
5. Say in a few lines what changed (sound, setting, old → new), and rebuild the lab so its "game version" matches.

## Sound and accessibility

- A master volume, and separate effects and music volumes, in the game's settings.
- Never put information only in a sound. Every sound that matters (your turn, a reaction window) has a visual counterpart.
- No sudden loud sounds. The mix check in the lab is how you find them.
