# Phase 4 — art: the first table, with its rulebook

**Command:** `/dbgc:art`
**Goal:** The person's first game is a good-looking game they can understand: a look settled before building and checked by the agent and a fresh reviewer, a table that shows clearly what is going on, and a rulebook inside the game. The person judges finished work instead of steering every pixel, and has a game they enjoy building on. Sounds follow, tuned by ear in a sound lab.
**Reads:** `design/game-brief.md`, `design/rules.md`, `design/status.md`, the headless game.
**Writes:** `design/art-bible.md` (from `core/templates/art-bible.md`), the game's interface, the rulebook in the game, `design/sound-lab.html`, the game's sound list file, and later `design/sound-settings.json` from the person.
**Skills:** `art-direction`, `rulebook`, `sound-lab`.

## Steps

1. **The deferred interview.** Ask what the first interview left for now: theme and tone, real-world materials the person likes, a naming source, sound and music, accessibility needs. 3 to 5 questions, "pick for me" accepted.
2. **Pick a direction.** Following the `art-direction` method, make two or three quick mockups of the table mid-game, each from a different central image and set of materials. Static mockups only: nothing is wired to the engine yet. The person picks one, or mixes.
3. **Write the art bible** from the pick: central image, materials, the table, living details and their cap, icon style, naming source, table talk, readability rules, motion rules.
4. **Name things.** Using the naming source, rename the game's components, places and powers if the person wants. Change them in the game's data file and in `rules.md`.
5. **Build the interface** on the headless game, in the chosen direction, for the target devices. Readability first: before any decoration, the table must answer at a glance whose turn it is, what I can do now, what just happened, what each player has (and what I hold in secret), and who is ahead. Every move happens on the table itself (choose the piece, then the place), not through a form. Every change that matters animates so the eye can follow it: a card travels to a hand, a score ticks up, a piece slides in.
6. **Build the rulebook** inside the game, following the `rulebook` skill: an object from the game's world, one click away from setup and from the table, chapters in play order, a plate filmed from the real game on every chapter, numbers read from the game's data.
7. **Self-review.** Screenshot every main screen and the rulebook's pages (see the `art-direction` skill for engines and non-browser games), and check each against the art bible, the slop list and the readability questions in step 5. Fix and screenshot again.
8. **Fresh eyes.** Hand only the screenshots and the art bible to a clean reviewer that never sees the code (in Claude Code: the `fresh-eyes` agent), for the look and the table read. Then run the rulebook's comprehension check with a new reviewer. Use another model as well when the person has one. Fix what they find.
9. **The person's first game.** Show the screens and what the reviews changed, then ask them to play one full game, against bots or pass-the-device, with the rulebook open if they like. Ask what felt off in the rules, the look and the book. Fix rules bugs now and update `rules.md`, the data file and the affected plates. This is the first playable version.
10. **Sound.** Following the `sound-lab` skill, write the sound list, generate the effects in code, and build `design/sound-lab.html`. The person tunes by ear and exports `sound-settings.json`; you check it and apply it. Sound may come after the first game if the person is eager to play.
11. **Feedback rounds.** Two rounds of feedback on the look is the target; record the count.

## Exit check

- [ ] `design/art-bible.md` is filled, including the readability and motion rules.
- [ ] Every main screen and every rulebook page was screenshotted and self-reviewed; the reviewer found none of the slop list, and the table read was clear.
- [ ] The rulebook passed its comprehension check, and every numbered rule in `rules.md` has a home in it.
- [ ] Colourblind-safe player colours, text readable on a phone, reduced motion respected (in the game and in the book's clips).
- [ ] The person played one full game; their notes are handled or listed. Record the first playable date in `status.md`.
- [ ] The sound lab opens, plays every sound, and its export was applied (or the person chose to skip sound).
- [ ] The person signed off, and the number of feedback rounds is recorded in `status.md`.
- [ ] `design/status.md`: phase 4 done, next is `/dbgc:balance` (or `/dbgc:online` if the game has no powers, factions or add-ons and the person wants to skip the arena).
