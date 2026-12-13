# Phase 1 — create: the interview

**Command:** `/dbgc:create [pitch]`
**Goal:** Find out what the game is, in enough detail to build a first playable version, and write it down.
**Reads:** nothing required. If `design/game-brief.md` already exists, read it and offer to revise it instead of starting over.
**Writes:** `design/game-brief.md` (from `core/templates/game-brief.md`) and `design/status.md` (from `core/templates/status.md`).
**Skills:** none required. Load `rules` only if the person asks about rules fidelity in detail.

## How to run the interview

- Ask only what changes how the game is built. Look and feel wait until the game can be played (phase 5).
- Ask in short rounds of 3 to 5 questions. Use the agent's question tool when it has one, otherwise a numbered list in one message.
- Every question accepts "pick for me". When the person says that, always make a pick: state it and the reason in one line, record it under **Picks made for the person**, and move on. A delegated answer is a pick, not an invention. For inspirations, pick one or two existing games whose mechanics fit the pitch and say which part fits; they are labelled as your pick, not as games the person loves.
- If the person passed a pitch with the command, treat it as the answer to the first question.
- Never invent an answer the person neither gave nor delegated. Anything still unknown at the end goes into the brief's **Open questions**.

### Round 1 — the idea

1. The pitch, in one or two sentences.
2. Inspirations, and what the person loves about each one.
3. Rules fidelity: **faithful** (the inspiration's rules as closely as possible), **tweaked** (its core loop with the person's own changes) or **loose spinoff** (borrows a feeling or a mechanic; the rest is new).
4. Who it is for: friends, family, a gaming group, strangers online.

Whatever the fidelity, say once, plainly: the game gets its own name, theme, component names, art and rule text. No logos, characters or art from the inspiration go into the project. Mechanics can be reused; words and pictures cannot.

### Round 2 — what shapes the build

1. Player count, and whether the game must work at 2.
2. Target game length.
3. Hidden information: secret hands, secret goals, hidden roles, or none.
4. Luck: dice, shuffled decks, random setup, or none.
5. Player interaction: trading, attacking, blocking, negotiating.

### Round 3 — how people play

1. Modes wanted: same device, pass-the-device, same network, internet.
2. Bots: yes or no, how many difficulty levels, and whether bots fill empty online seats.
3. Devices: desktop, phone, tablet.
4. Stack: the person's preference, or you recommend one with your reasons.

On the stack: any language or engine works, as long as the game can run without its interface (the headless contract, in the `rules-spec` skill). With no preference, suggest TypeScript in the browser (Canvas or SVG) with a serverless relay, and give the reasons: friends join from a link, and the screenshot review works best in a browser. Say it is a suggestion.

### Round 4 — variety and add-ons

1. Factions, powers, secret goals or other per-player differences.
2. Variable setup: random board, dealt cards, scenarios.
3. Add-ons the person already has in mind. Each one is listed in the brief as a balance-test item.

Skip a round's questions that earlier answers already settled (a 2-player abstract game with no luck needs no question about dealt powers).

## Read-back

End by reading the brief back as one short page and asking for corrections. Apply them, then write the file.

## Exit check

- [ ] `design/game-brief.md` exists and every template section is filled or listed under Open questions.
- [ ] The person confirmed the one-page read-back.
- [ ] `design/status.md` exists, phase 1 is marked done, and phase 2 (`/dbgc:rules`) is next.

Then tell the person the next command in one line.
