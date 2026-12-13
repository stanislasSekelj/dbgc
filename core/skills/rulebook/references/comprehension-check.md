# Comprehension check

The builder can't judge whether the book teaches the game: they already know it. So the book is tested on a reader who knows nothing else.

## How

1. Screenshot every page of the book at phone size and at desktop size.
2. Write 8 to 12 questions a new player needs answered to play a full game, without answers on the same sheet. Always include:
   - How do you win?
   - What do you do on your turn, step by step?
   - What does each kind of move cost, and when can't you make it?
   - Pick one power: what does it do, and when?
   - How does the game end, and who wins a tie?
   - Plus one question per edge case a playtester asked about, and one per special system.
3. Give a fresh reviewer only the page screenshots and the questions: no code, no `rules.md`, no chat history. In Claude Code, use the `fresh-eyes` agent from the DBGC plugin; elsewhere, a new session or sub-agent with only those files.
4. Grade the answers against `rules.md`. A wrong or "the book doesn't say" answer is a gap: fix the page (usually a missing example or plate, not more text), screenshot again, and ask a new reviewer. Repeat until every answer is right.

## Also check

- Every number on the pages matches the game's data (they should come from it; check anyway).
- Every term used on the table appears in the game's words.
- No page needs scrolling inside it, and the text is readable at phone size.
