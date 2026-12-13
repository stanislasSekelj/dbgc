# sound-lab.html: the spec

One self-contained HTML page in `design/`, opened straight from disk or from the game's dev server. It reads the game's sound list and synth code (inline them at build time if the page must open from disk without a server). It follows the game's art bible, so it feels like part of the game.

## Layout

- A list of sounds, grouped by when they play, each with its name and its one-line "when". Sounds changed from the game version are marked.
- An editor for the selected sound: name, "when" line, waveform, buttons, then one control per param.
- An export area at the bottom.

## For each sound

| Control | What it does |
|---|---|
| Play | Plays the sound with the current settings. Space bar plays the sound on show. |
| Hear game version | Plays the sound with the game's current defaults, for an A/B comparison. |
| Nudge | Moves every param a small random step within its range (about ±10% of the range), and plays. For exploring. |
| Undo | Steps back through this sound's changes, one at a time. |
| Back to game version | Resets this sound to the game's defaults. |
| Waveform | Draws the sound's waveform as set, redrawn after every change. |
| Params | A slider plus a number box per numeric param, a select per choice param. A changed param is marked. Optionally, play each time a slider is let go. |
| Variants | Plays the variants one after another, so the person hears how much they differ. |

## Mix check

One button plays the sound list's `mix`: a typical turn, sounds at their real timing and volumes, through the game's master chain. It is how relative loudness is judged, rather than each sound alone. Show a simple level meter while it plays, and warn if the peak clips.

## Try a file

Load a sound file made elsewhere (WAV, MP3, OGG) and hear it through the game's own echo, filters and volume, so it can be compared fairly with the generated sound. Files stay in the page and are not saved. A checkbox plays the file instead of the synth for the selected sound.

## Music

List the music loops with their source and licence, a play/stop button, and a volume slider each. Music volume goes into the export.

## Export

- **Save** downloads `sound-settings.json` (format: `core/templates/sound-settings.json`).
- **Copy** puts the same text on the clipboard, for pasting to the agent.
- The export records only sounds whose settings differ from the game version, plus music volumes, the lab version and the sound list version.
- **Export WAV** renders every sound (or the selected one) to WAV files, 3 to 5 variants each, and downloads them as one zip or one file at a time. See `wav-export.md`.
- The page keeps the person's work in the browser's local storage, so a reload loses nothing. A "Clear all changes" button asks before clearing.

## Quality bar

- Usable with the keyboard alone; every control has a visible focus.
- Buttons at least 44 px tall.
- Works on a phone (the list collapses above the editor).
- The first Play click starts the audio engine; say so if the browser blocks sound until a click.
- No dependency that needs installing; one file.
