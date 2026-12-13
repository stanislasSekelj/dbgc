# Phase 7 — ship: publish

**Command:** `/dbgc:ship`
**Goal:** A friend can join from a link, and the project is safe and clear to publish.
**Reads:** every file in `design/`.
**Writes:** the deployed game, the game's `README.md`, licence files, and the final `design/status.md`. The rulebook already exists (phase 4); this phase brings it up to date.

## Steps

1. Deploy, using the command recorded in `online-plan.md`. Before deploying, run the contract checks and the build.
2. Bring the rulebook up to date with the `rulebook` skill: refilm every plate (tuning and online play may have changed the table), add a chapter on joining a room if the game plays online, and rerun its comprehension check if any rule changed since phase 4.
3. Write the README: what the game is, a screenshot, the link, how to run it locally, how to run the checks and the arena.
4. Licences. Suggest MIT for the code and CC BY 4.0 for the art, sound and rules text; the person decides. List every music loop and third-party asset with its source and licence (CC0 or public domain for music, per the decisions).
5. Identity check: no names, logos, characters, art or copied rule text from the inspiration anywhere in the project, including file names, comments and commit messages the person is about to publish.
6. Ask before anything public. Creating a repository, pushing, or deploying to a public URL needs the person's yes.

## Exit check

- [ ] A friend (or the person on a second device) joined from the link and played.
- [ ] README and licences are written; the rulebook's plates show the shipped game.
- [ ] The identity check found nothing.
- [ ] `design/status.md`: phase 7 done, with the link.
