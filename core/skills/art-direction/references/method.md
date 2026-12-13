# The method, part by part

Ask the person the deferred art questions first (theme and tone, real-world materials they like, a naming source, sound, accessibility). Then work through each part. Write every answer into the art bible with a one-line reason.

## 1. One central image

A single sentence describing a place and a moment in which this game is being played, inside its own world. Everything else grows from it.

How to find it:
- Who in the game's world would play this game, and where would they sit?
- What time of day is it, and what is the light source?
- What else is on that table that has nothing to do with the game?
- What would the box and the pieces be made of, if a craftsperson of that world made them?

Write three candidate sentences that differ in place, light and craft, not in adjectives. Reject any candidate that could describe a hundred other games in the genre. A good central image names a specific surface and a specific light.

## 2. Two or three real materials

Materials, not colours. A colour palette is derived from the materials afterwards, never chosen first.

For each candidate material, answer:
- How is it made, and how does it age or wear?
- How does light hit it: does it shine, absorb, scatter?
- What would a counter, a card, a button and a panel look like if made from it?

Pick two or three that contrast (one hard, one soft; one dark, one light). Every interface element must be one of them. A panel that is "just a dark rectangle" is a missing material.

Rendering rules:
- Matte shading. Highlights only where the material really shines.
- Grounded shadows: soft, offset away from the light source, darker at the contact point. Nothing glows unless it is a light source in the world.
- Texture is subtle and large-scale (grain, weave, paper tooth), never a busy tiled pattern behind text.

## 3. The table

- The board lies on a surface made from one of the materials, with a visible edge.
- The camera looks at the table, not at a webpage. The viewport edge is the table edge or the room, never empty black.
- Each player has a presence: a hand of cards held low, a tray, a seat marker, a mat. Other players' presences are visible at the table's edges.
- Panels (log, scores, menus) are objects on the table: a ledger, a card, a tray, a slate. Not floating windows.

## 4. Living details, capped

- At least one small in-world detail per screen or tile type: something that moves, flickers, sways or catches light.
- Cap: a few at a time on screen, slow, low contrast. They are noticed on the third look, not the first.
- Never on anything clickable, never near a move target, never on top of game state.
- All of them stop when the player prefers reduced motion.

## 5. One icon style

- One style for every icon: same stroke weight, same corner treatment, same lighting.
- No system emoji anywhere in the interface (they change look per device and clash with any style).
- Pieces and tokens get a little volume, an outline, and a contact shadow, so they read as objects.
- Resources and powers have icons drawn for this game, from the materials.

## 6. A naming source, not a name list

Pick one real source and draw every name from it: parish or ship registers, the place names of one real region, the vocabulary of one trade or craft, old maps, a dead language's everyday words. The source gives names a shared texture and keeps them away from the genre's most common picks.

Rules:
- Write the source into the art bible, with how names are formed from it.
- Avoid the first word that comes to mind for any genre ("shadow", "ember", "void", "crystal" in fantasy, for example). If a name sounds like a thousand other games, draw again.
- Never reuse names from the game's inspiration.

## 7. Plain table talk

Interface text reads like people at a table.
- "Your turn", "What happened", "Pass", "Pick a card" rather than "Action required", "Event log", "Submit", "Select item".
- Sentence case, short, no all-caps labels.
- The log tells the story of the game in the game's own names.

## Mockups

Two or three quick mockups of the main screen, each from a different central image and materials. Same layout, same game state, so the person compares looks, not layouts.
- In the browser: a static page per mockup, with the board, one player's hand and the table. A screenshot of each is enough.
- Elsewhere: a single scene per mockup, or a still image.
- Under each mockup, write the central image and the materials in one line each.
- Ask which one, or which parts of which. "Pick for me" is allowed: pick, and say why.

Mockups are quick. Do not polish them; the polish goes into the real build.
