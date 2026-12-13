# Phase 7 — ship: publish

**Command:** `/dbgc:ship`
**Goal:** A friend can join from a link, and the project is safe and clear to publish.
**Reads:** every file in `design/`.
**Writes:** the deployed game, the game's `README.md`, a rulebook in the game's own words (`RULES.md` or a page in the game), licence files, and the final `design/status.md`.

## Steps

1. Deploy, using the command recorded in `online-plan.md`. Before deploying, run the contract checks and the build.
2. Write the rulebook for players from `design/rules.md`: short, friendly, in the game's own words, with the game's own component names.
3. Write the README: what the game is, a screenshot, the link, how to run it locally, how to run the checks and the arena.
4. Licences. Suggest MIT for the code and CC BY 4.0 for the art, sound and rules text; the person decides. List every music loop and third-party asset with its source and licence (CC0 or public domain for music, per the decisions).
5. Identity check: no names, logos, characters, art or copied rule text from the inspiration anywhere in the project, including file names, comments and commit messages the person is about to publish.
6. Ask before anything public. Creating a repository, pushing, or deploying to a public URL needs the person's yes.

## Exit check

- [ ] A friend (or the person on a second device) joined from the link and played.
- [ ] README, rulebook and licences are written.
- [ ] The identity check found nothing.
- [ ] `design/status.md`: phase 7 done, with the link.
