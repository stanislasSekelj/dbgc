---
name: rulebook
description: Build a digital board game's rulebook for people who have never played it, inside the game and in the game's own look. Chapters in play order, a plate on every chapter (screenshots and short silent clips filmed from the real game by replaying a seed), numbers read from the game's own data, and a comprehension test by a reviewer who sees only the book. Use when writing a rulebook, a how-to-play page, a rules screen or power descriptions, or when players say they don't understand the game.
---

# Rulebook

`design/rules.md` is written for the builder and the bots: numbered, exhaustive, dry. The rulebook is written for a person who has never played and has nobody to teach them. A game whose rules are only in the builder's head is not playable by anyone else, so the first version the person plays already has its rulebook.

## The method

1. **It is an object from the game's world.** A book, a manual, a field guide, a set of cards, a scroll: chosen from the art bible's central image and materials, on the same table as the game. Never a web documentation page or a modal of bullet points. See [references/structure.md](references/structure.md).
2. **It is one click away, everywhere.** From the setup screen and from the table mid-game, without losing the game (a new tab, or an overlay that keeps the game's state). Every power, piece and term the game shows links to its entry in the book.
3. **Chapters follow the order of play.** What the game is and how to win, what is on the table, setting up, a turn, each kind of move, the special systems, the powers, the end. Then a turn at a glance on one page, and the game's words. See [references/structure.md](references/structure.md).
4. **Show, then tell.** Every chapter has at least one plate: a screenshot of the real game, or a short silent clip filmed from it, with a caption that tells one concrete example with named players. Plates are filmed by replaying a seed and a move list through the headless contract, so they are exact and can be filmed again after any change. See [references/plates.md](references/plates.md).
5. **Numbers come from the game, never retyped.** Costs, counts, points to win, power values: the book reads them from the same data the engine uses. When balance tuning changes a number, the book changes with it.
6. **Every rule has a home.** Each numbered rule in `rules.md` maps to a place in the book (keep the map in the book's source, not on the page). Edge cases go in margin notes next to the rule they qualify, not in a separate FAQ.
7. **Test it on someone who sees only the book.** A fresh reviewer gets screenshots of the book's pages and nothing else, and answers questions about how to play. Every wrong answer is a gap in the book. See [references/comprehension-check.md](references/comprehension-check.md).

## Writing

- The game's own words for everything, in the voice of the art bible's table talk. The same word for the same thing on every page and on the table.
- One idea per paragraph. The example comes before the rule it illustrates.
- Say what the player does, in the second person: "Choose a tile, then place two workers on it."
- No rule numbers, no "the player shall", no software words ("click the button" becomes "choose", unless the action really is a click).
- A power's entry says what it does, when it can be used, and the one question players will ask about it, answered.

## Done when

- Reachable from setup and from the table; every term on the table links to its entry.
- Every chapter has a plate filmed from the real game, and the clips show their poster still when reduced motion is on.
- Every numbered rule in `rules.md` has a home; every number on the page comes from the game's data.
- Readable on a phone (one page at a time) and on a desktop (two pages, or one wide one).
- A reviewer who saw only the book answered every comprehension question correctly.
