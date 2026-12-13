# Phase 5 — art: direction and polish

**Command:** `/dbgc:art`
**Goal:** A look settled before building and checked by the agent and a fresh reviewer before the person sees it, so the person judges finished work instead of steering every pixel. Plus the game's sounds, tuned by ear in a sound lab.
**Reads:** `design/game-brief.md`, `design/rules.md`, `design/status.md`, the running prototype.
**Writes:** `design/art-bible.md` (from `core/templates/art-bible.md`), the styled interface, `design/sound-lab.html`, the game's sound list file, and later `design/sound-settings.json` from the person.
**Skills:** `art-direction`, `sound-lab`.

## Steps

1. **The deferred interview.** Ask what the first interview left for now: theme and tone, real-world materials the person likes, a naming source, sound and music, accessibility needs. 3 to 5 questions, "pick for me" accepted.
2. **Pick a direction.** Following the `art-direction` method, make two or three quick mockups of the main screen, each from a different central image and set of materials. The person picks one, or mixes.
3. **Write the art bible** from the pick: central image, materials, the table, living details and their cap, icon style, naming source, table talk, readability rules, motion rules.
4. **Name things.** Using the naming source, rename the game's components, places and powers if the person wants. Update `rules.md` to match.
5. **Build** the chosen direction into the real interface.
6. **Self-review.** Screenshot every main screen (see the skill for engines and non-browser games), and check each against the art bible and the slop list. Fix and screenshot again.
7. **Fresh eyes.** Hand only the screenshots and the art bible to a clean reviewer that never sees the code (in Claude Code: the `fresh-eyes` agent). Use another model as well when the person has one. Fix what they find.
8. **Sound.** Following the `sound-lab` skill, write the sound list, generate the effects in code, and build `design/sound-lab.html`. The person tunes by ear and exports `sound-settings.json`; you check it and apply it.
9. **Show the person** the screens together with what the reviews changed. Two rounds of feedback is the target.

## Exit check

- [ ] `design/art-bible.md` is filled, including the readability and motion rules.
- [ ] Every main screen was screenshotted and self-reviewed; the reviewer found none of the slop list.
- [ ] Colourblind-safe player colours, text readable on a phone, reduced motion respected.
- [ ] The sound lab opens, plays every sound, and its export was applied (or the person chose to skip sound).
- [ ] The person signed off, and the number of feedback rounds is recorded in `status.md`.
- [ ] `design/status.md`: phase 5 done, next is `/dbgc:online`.
