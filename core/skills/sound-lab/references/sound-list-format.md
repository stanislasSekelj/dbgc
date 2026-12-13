# The sound list

One file in the game's code holds every sound. The game reads it to play sounds; the lab reads it to build its controls. Use the stack's natural format (a JSON file, or a module exporting a plain object). The shape:

```json
{
  "version": 3,
  "groups": [
    { "id": "turn", "name": "Turns", "when": "At the start and end of each player's turn" },
    { "id": "pieces", "name": "Pieces", "when": "When anything is placed, moved or removed" }
  ],
  "sounds": [
    {
      "id": "turn-start",
      "name": "Your turn",
      "group": "turn",
      "when": "Plays once when it becomes your turn, only on your device",
      "synth": "bell",
      "params": [
        { "id": "pitch",  "name": "Pitch (Hz)",       "min": 80,  "max": 1200, "step": 1,    "default": 440 },
        { "id": "decay",  "name": "Ring length (s)",  "min": 0.1, "max": 4,    "step": 0.05, "default": 1.2 },
        { "id": "volume", "name": "Volume",           "min": 0,   "max": 1,    "step": 0.01, "default": 0.6 },
        { "id": "shape",  "name": "Tone",             "options": ["sine", "triangle"], "default": "sine" }
      ],
      "variants": { "count": 4, "vary": { "pitch": 3, "volume": 8 } }
    }
  ],
  "music": [
    {
      "id": "table-loop",
      "name": "Background loop",
      "file": "assets/music/table-loop.ogg",
      "source": "https://example.org/where-it-came-from",
      "licence": "CC0",
      "default": { "volume": 0.3 }
    }
  ],
  "mix": [
    { "at": 0.0, "sound": "turn-start" },
    { "at": 0.9, "sound": "piece-place" },
    { "at": 1.6, "sound": "dice-roll" }
  ]
}
```

## Fields

- `version`: raised whenever sounds or their params change. The lab and the export carry it.
- `groups`: the lab lists sounds grouped by when they play, with each group's `when` line.
- `sounds[].id`: stable, lowercase with dashes. Never reuse an id for a different sound.
- `sounds[].when`: one line saying when the sound is heard. The lab shows it under the name.
- `sounds[].synth`: which synth function plays it. The synth functions live in the game's code, shared with the lab.
- `params`: numeric params have `min`, `max`, `step`, `default`; choice params have `options` and `default`. Names are plain words with units.
- `variants`: how many variants the WAV export renders (3 to 5), and how much each param may vary between them, in percent. In the game, the same variation is applied live so repeated plays don't sound identical.
- `music`: each loop with its file, source URL and licence. Only public-domain or CC0 loops.
- `mix`: the "typical turn" the lab's mix check plays, as sound ids with start times in seconds.

The example values above are placeholders showing the shape. Every game names and designs its own sounds.
