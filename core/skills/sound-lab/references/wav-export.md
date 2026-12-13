# WAV export

Games in engines such as Godot or Unity cannot run the browser synth. The lab renders each tuned sound to WAV files, and the engine plays those.

## Rendering

- Render offline (in the browser: an offline audio context), with the same synth code and the same echo and filters as the game, at 44,100 Hz or 48,000 Hz, 16-bit, mono unless the sound is meant to be stereo.
- Length: the sound plus its tail, trimmed when it falls below about −60 dB. A short fade-out avoids clicks.
- Normalise each sound to a consistent peak (about −1 dBFS), then apply its volume setting, so the relative loudness from the mix check survives.

## Variants

Each sound gets **3 to 5 variants**, as set by `variants.count` in the sound list, so repeated plays don't sound identical.

- Variant 1 is the settings exactly as tuned.
- Other variants vary each param named in `variants.vary` by up to that percentage, from a fixed seed, so the export is the same every time.
- File names: `<sound-id>-<n>.wav`, for example `turn-start-1.wav` … `turn-start-4.wav`.

## In the engine

- Import the folder as-is. Keep the ids as file names, so the agent can match files to the sound list.
- At play time, pick a variant at random (not the same as the previous one), and apply the same small pitch and volume variation if the engine supports it.
- Re-export after every tuning round. The export includes a small `sounds.json` listing the ids, variants and the sound list version, so the engine can check it has the current set.

## When the person cannot run the lab

The agent can render the WAV files with a headless browser driving the lab's export, or with a small script in any language that reimplements the synth for offline rendering. Prefer the lab: one synth, one source of truth.
