# Taking screenshots in any stack

The review needs images of each main screen in a known game state. Load states from a seed and a list of moves (the headless contract makes this possible), never by playing by hand.

## Browser games

- Add a way to open the game at a given state, for example a URL parameter with a seed and a move count in development builds only.
- Drive a browser with whatever the agent has (a browser tool, or a test runner such as Playwright or Puppeteer) and save one image per screen per size.
- Capture desktop (about 1440 × 900) and phone (about 390 × 844). Capture once with reduced motion on.

## Engines (Godot, Unity and others)

Ask the project for a small **capture mode**: a command-line flag or a separate scene that

1. loads each listed screen with a set state (seed plus moves),
2. waits for animations to settle,
3. saves an image of the viewport to a folder,
4. quits.

Most engines can save the viewport to an image from a script, and can run from the command line. Keep the capture mode in the project, so every review uses the same states.

## Native apps and anything else

If the agent cannot run the game or capture it, ask the person for screenshots of the listed screens at the listed states. Give them the list and the states as a numbered checklist.

## Where to put them

Save screenshots to a folder outside `design/` that is ignored by version control (for example `screenshots/review-<date>/`), named by screen and size. Only the final, approved set is worth keeping.
