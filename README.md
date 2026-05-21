# 2048 Game

## [DEMO LINK](https://sonik-boom71.github.io/2048-game/)

---

## About the project

A browser implementation of the classic **2048 puzzle game** — the addictive sliding tile game originally created by Gabriele Cirulli.

The goal is simple: slide tiles on a 4×4 grid to combine matching numbers. Every merge doubles the value — keep going until you reach the **2048** tile. The game ends when no more moves are possible.

---

## How to play

- Press **← → ↑ ↓** arrow keys to slide all tiles in a chosen direction
- When two tiles with the same number collide — they **merge into one**
- After each move a new tile (**2** or **4**) appears on a random empty cell
- **Score** increases with every merge — the added value equals the merged tile
- You **win** when a tile reaches **2048**
- You **lose** when the board is full and no moves are left
- Press **Start** to begin a new game at any time

---

## Features

- Clean 4×4 game board with colored tiles
- Score counter that updates on every merge
- Win / Game over detection with status messages
- New game button restarts from scratch
- Fully keyboard-controlled (arrow keys)
- Responsive layout

---

## Technologies

- **HTML5** — semantic game board markup
- **SCSS** — tile colors, grid layout
- **JavaScript** — ES6+, OOP game logic in `Game` class
- **Parcel** — bundler and dev server
- **Cypress** — end-to-end gameplay tests

---

## Run locally

```bash
git clone https://github.com/sonik-boom71/2048-game.git
cd 2048-game
npm install
npm start
```

Open [http://localhost:1234](http://localhost:1234) in your browser.
