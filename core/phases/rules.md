# Phase 2 — rules: the rules spec

**Command:** `/dbgc:rules`
**Goal:** Turn the brief into rules precise enough that two people (or a person and a bot) could never disagree about what is legal.
**Reads:** `design/game-brief.md`, `design/status.md`.
**Writes:** `design/rules.md` (from `core/templates/rules.md`).
**Skills:** `rules-spec`.

## Steps

1. Read the brief. If it has open questions that block the rules (player count, win condition, hidden information), ask them first, 3 to 5 at a time.
2. Write the components: every piece, card, token, board space and counter, with how many of each.
3. Write setup, the turn structure, every move, scoring and the end of the game, in numbered rules.
4. Write the edge cases: ties, empty decks, no legal move, a player leaving, simultaneous effects, anything "at the same time".
5. Map the rules to the five operations of the headless contract (the `rules-spec` skill has the contract and its checks): who is active in each step, which moves exist, what each player may see.
6. List every power, faction and add-on in one table, each with a one-line note on how a bot should play it and a "needs people" tag where bots cannot judge it.
7. Write everything in the game's own words. If the brief says **faithful** or **tweaked**, rewrite the inspiration's rules from scratch rather than paraphrase its rulebook, and use the game's own component names.

## Exit check

- [ ] Every rule is numbered, and the spec's ambiguity sweep (in the `rules-spec` skill) finds nothing open.
- [ ] Each of the five operations is described for every phase of a turn.
- [ ] Every source of randomness is listed and comes from the seed.
- [ ] Every power has a bot note, and human-dependent powers are tagged "needs people".
- [ ] The person has read the rules summary and agreed.
- [ ] `design/status.md`: phase 2 done, next is `/dbgc:prototype`.

A rule change after the arena has run marks the balance report out of date in `status.md`, and phase 5 must be rerun. A rule change after phase 4 also means updating the rulebook page and refilming its plates.
