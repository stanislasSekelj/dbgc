# Plates

A plate is a picture of the real game on a book page: a still, or a short silent clip that loops. Every chapter has at least one. Plates are what make a rulebook readable by someone who has never seen the game, and they are cheap to make because the game runs headless.

## Kinds

- **Still:** the table at a moment that shows what the text explains. Crop to the part that matters; a full-screen screenshot shrunk to a column is unreadable.
- **Clip:** 3 to 8 seconds, silent, looping, showing one thing happening (a move, a scoring, a power used). Clips are for anything that changes: a still cannot show cause and effect.
- **Close-up:** a crop of a component, a card or a token, for the "what is on the table" chapter.

## Filming from a replay

Never hand-play to get a shot. Stage it:

1. Write a short scene: a seed, a list of moves that reaches the moment, then the moves to film. Name the scene after its plate. The headless contract makes this exact: the same seed and moves always give the same table.
2. Load the scene in the real interface, with the real art and animations, at the book's plate size (not the window's).
3. Capture. In a browser game, a browser automation tool that records video (for example Playwright's video recording) or a screenshot sequence. In an engine, its own capture or recording tool. Record only the plate's area.
4. Save the clip in a format the target plays everywhere (WebM or MP4 for the web), and its first or best frame as a poster still. Keep each clip small (aim for under 1 MB).
5. Keep the scenes in the game's code, with one command that films every plate again. Rerun it after any change to the art or the rules; a plate that shows an old look teaches the wrong game.

## On the page

- A number and a caption. The caption tells the example with named players and the game's words: who did what, and what happened because of it.
- Alt text that describes what happens, for screen readers.
- Clips play muted and loop, only while the page is in view. With reduced motion, show the poster still and a play control instead.
- While a page is turning, show posters, not clips.

## Which moments to film

At least: a game in progress (chapter 1), setup, one full turn, each kind of move, each special system, one use of each kind of power, the end and the score. Also film any moment a playtester asked about.
