# Snake

> Eat, grow and survive: the classic snake game split into small, focused modules.

![Snake screenshot](screenshot.webp)

**Play it live:** <https://devinleetech.com/games/snake/index.html>  
Part of my [browser games collection](https://devinleetech.com/games.html) · Category: Quick classics · Build level: Beginner

## How to play

- Steer with the arrow keys, **WASD**, or by swiping on a touch screen.
- Eat food to grow and score 10 points each time.
- Don't hit the walls or your own body.

## Features

- Ready, playing and game-over screens
- Saved high score with a "new best" sound
- Sound effects with a mute button that remembers your choice
- Short delay after dying so a frantic key press doesn't skip the game-over screen

## What I built and what it shows

- Organised the game into **ES modules**, one job per file: `snake.js`, `food.js`, `grid.js`, `input.js`, `sound.js` and `game.js` (the main loop).
- Built input handling that supports keyboard and touch swipes in the same code.
- Saved the high score and the mute setting in `localStorage`.

## Tech

Plain HTML, CSS and JavaScript (ES modules). Because it uses `import`, open it through a local web server or the live site rather than double-clicking the file (see below). It is a static site: no server, no build step and no external libraries, so it runs from any static host (I use GitHub and Cloudflare Pages).

## Files

```text
index.html  Page layout and styling
game.js     Main loop, game states, score and high score
snake.js    The snake: movement, growing, collisions
food.js     Food placement
grid.js     Grid size and boundary check
input.js    Keyboard and swipe input
sound.js    Sound effects and mute setting
```

## Run it on your own computer

This game uses JavaScript modules, which browsers will not load from a double-clicked file. Start a tiny local server from this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/index.html>.

## Customising

`SCORE_PER_FOOD`, `RESTART_DELAY_MS` (top of `game.js`), `SNAKE_SPEED` (`snake.js`) and `GRID_SIZE` (`grid.js`). Each file starts with comments explaining how it is organised.

## Saved data

High score and mute setting, in `localStorage`. If the browser blocks storage (for example in private mode) the game still works, it just won't remember anything.

## Notes

- The **Back to Games** link in `index.html` points to `../../games.html`, the Games page of my website. If you run this folder on its own, change or remove that link.
- Works with mouse, touch and keyboard where the game allows it, on both phones and desktops.
