# Reviews

Two reviews happen before the person sees any styled screen: your own, then a fresh reviewer's.

## Self-review

1. List the main screens: the table mid-game, a player's turn with move targets showing, the reaction or pick moment (if any), the end of game, the lobby or setup, and the phone layout of the table.
2. Screenshot each at desktop size and at phone size (about 390 × 844).
3. For each screenshot, answer in writing:
   - **Slop list:** go through every item, "seen" or "not seen".
   - **Art bible:** is every element made of one of the materials? Is the table there? Is the icon style consistent? Are the names from the naming source? Is the text table talk?
   - **Table read:** from this screen alone, can you tell within two seconds whose turn it is, what the player can do now, what just happened, what each player has (and what is hidden), and who is ahead? A number with no label, a list of events that only a log can explain, or a move made through a form instead of on the table fails this. Are player colours distinguishable in a colourblind simulation (red-green and blue-yellow)? Is every text readable at phone size?
   - **Motion:** does each animation explain something? Is it all off with reduced motion?
4. Fix everything found, screenshot again, and repeat until a full pass finds nothing.
5. Keep a short list of what changed. The person sees it later.

## Fresh eyes

A reviewer who has never seen the code catches what the builder stopped seeing.

What the reviewer gets: the screenshots, the art bible, and the slop list. Nothing else: no code, no file paths, no chat history.

What the reviewer returns, per screenshot:
- slop list items seen, with where on the screen;
- places where the art bible is not followed;
- the table read: which of whose turn, what can I do, what just happened, what each player has, and who is ahead were slow or missing;
- the one change that would most improve the screen.

In Claude Code, use the `fresh-eyes` agent from the DBGC plugin. Elsewhere, start a new session or sub-agent with only those files. When the person has another model available (another vendor's, or a different model of the same vendor), ask it as well, with the same files and the same prompt.

Then fix what the reviewers found, re-run your self-review, and only then show the person.

## Showing the person

Show: the screenshots, a one-paragraph summary of the direction, and the list of what the reviews changed. Ask for feedback once, in a single round. The target is two rounds of feedback in total. Record the count in `design/status.md`.
