# Sketchle

A daily guessing game: a terrible toddler scribble slowly becomes a real drawing.
Five guesses. Every wrong guess reveals the next, better drawing.

Plain HTML/CSS/JS. No build step, no backend.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Add a puzzle

1. Make six drawings, same canvas size (1200x1200 recommended), transparent background:

   ```
   puzzles/004/0.webp   the toddler scribble you start with
   puzzles/004/1.webp   after wrong guess 1
   puzzles/004/2.webp   after wrong guess 2
   puzzles/004/3.webp   after wrong guess 3
   puzzles/004/4.webp   after wrong guess 4
   puzzles/004/5.webp   the full illustration (shown on a win, or after the 5th wrong guess)
   ```

2. Add one line to `puzzles.js`:

   ```js
   { id: "004", answer: "bicycle", aliases: ["bike"] },
   ```

The three included puzzles (cat, house, fish) use generated placeholder images. Overwrite them with your own art whenever you like.

## How the daily puzzle works

`puzzleIndex = (days since SKETCHLE_LAUNCH_DATE) % number of puzzles`, using the player's local calendar day. Everyone on the same date sees the same drawing. Progress, streaks and stats are stored in the browser's `localStorage`.

## Testing helpers

- `index.html?day=2` plays puzzle for day 2 (shows "test mode")
- `index.html?reset` clears saved progress and stats

## Known limits

- Answers are in `puzzles.js` and image names are guessable, so a determined player can peek. Fine for a casual game. To harden it later, serve only today's puzzle from a small serverless function.
- Guesses are free text (no autocomplete list), so typos count as wrong guesses.
