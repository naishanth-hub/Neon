# Neon Word Rain

A neon arcade typing game in a single HTML file. Words fall onto a glowing grid. Type each one before it reaches the line at the bottom.

## Play

Open `index.html` in any web browser. Nothing to install.

## How it works

- Each word scores 1 point per letter (for example, `rocket` = 6 points).
- Clearing words in a row raises your combo (up to x8). A typo or a missed word resets it.
- Every 10 words cleared moves you up a level, and words fall faster.
- You have 3 lives. A missed word costs one.
- The level progress bar shows how close you are to the next level.
- The speed bar shows your live typing speed in WPM (full at 100) and how fast words are falling.
- Esc, Enter or Space clears your input. Enter starts a new game.

Your best score is saved in your browser.

## Customize

- Edit the `WORDS` list near the top of the script to change the words.
- Adjust `speed()` and `spawnEvery()` to make the game easier or harder.
