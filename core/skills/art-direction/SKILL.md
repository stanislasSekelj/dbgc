---
name: art-direction
description: Give a digital board game a look that reads as a real object on a real table rather than a software dashboard, without dozens of feedback rounds. Settles a direction before styling (one central image, two or three real materials, the table, capped living details, one icon style, a naming source), then self-reviews screenshots against a list of AI-slop patterns and gets a fresh-eyes review. Use when styling, theming or naming anything in a game, picking fonts, colours or icons, or reviewing how a game looks.
---

# Art direction without 100 iterations

Left alone, an AI agent styles a game like a dark-mode software dashboard with a themed font on top. The fix is to replace every web idea with a physical tabletop idea, and to check your own work before the person sees it.

This skill teaches how to choose, not what to choose. Any list of examples becomes the next generation's default, so where examples appear they show the shape of an answer, and you must not reuse them.

## The process (always in this order)

1. **Pick a direction.** Make two or three quick mockups of the main screen, each from a different central image and set of materials. The person picks one, or mixes. ([references/method.md](references/method.md#mockups))
2. **Write the art bible** (`core/templates/art-bible.md`) from the pick, before styling the real interface.
3. **Build** in the chosen direction.
4. **Self-review.** Screenshot every main screen. Check each against the art bible and the slop list. Fix, then screenshot again. ([references/review.md](references/review.md))
5. **Fresh eyes.** A separate reviewer critiques the screenshots: at minimum a clean sub-agent that sees only the screenshots and the art bible, never the code; another model as well when the person has one. ([references/review.md](references/review.md#fresh-eyes))
6. **Show the person** the result together with what the reviews changed.

## The seven parts of a direction

Each is a method. The details and the questions that lead to an answer are in [references/method.md](references/method.md).

1. **One central image.** One sentence the whole look grows from, chosen for this game.
2. **Two or three real materials**, chosen before any styling code. Every interface element is built from them, with matte shading and grounded shadows.
3. **The table, not only the board.** The board sits on a surface; players have a physical presence (hands, trays, seats) rather than floating in a void.
4. **Living details, capped.** At least one small in-world detail per screen or tile type, never on anything clickable, off when the player prefers reduced motion.
5. **One icon style.** No system emoji in the interface. Pieces get a little volume, an outline and a contact shadow.
6. **A naming source, not a name list.** Names come from a real source (registers, a region, a trade, old maps), so they avoid the genre's most common picks.
7. **Plain table talk.** Interface text reads like people at a table, not software labels.

## Readability comes first

Atmosphere never hides game state. Move targets are quiet but clear. Player colours stay distinguishable for colourblind players (check with a simulator, and pair colour with shape or pattern). Text stays readable on a phone. Motion explains what just happened; it never decorates.

## The slop list

The patterns to look for, described by how they look so the check works in any stack: [references/slop-list.md](references/slop-list.md). Load it for every self-review and give it to every reviewer.

## Screenshots outside the browser

Browser games: drive a browser and capture each screen. Engines (Godot, Unity and others) need a small capture mode that loads set scenes and saves an image of each. If even that is impossible, the person supplies screenshots. See [references/screenshots.md](references/screenshots.md).
