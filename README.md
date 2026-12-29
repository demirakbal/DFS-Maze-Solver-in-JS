# DFS Maze Generator and Solver

Watch a maze take shape one passage at a time, then find your way from the blue square to the green goal. Randomized depth-first search (DFS) builds the maze. You solve it with the arrow keys.

**[Play the maze on GitHub Pages](https://demirakbal.github.io/DFS-Maze-Solver-in-JS/)**

## How to play

1. Enter a grid size in **Rows/Columns**. Try `10` for a quick game, keep the default `20` for a 20 × 20 maze, or go up to `50`.
2. Click **Generate Maze**. Watch the blue square carve passages and backtrack from dead ends.
3. When the square returns to the top-left corner and stops, use **↑ ↓ ← →** to move through the openings. The green goal is in the bottom-right corner.
4. To play again, click the refresh icon or reload the page and generate a new maze.

## How the maze is built

Each cell starts with four walls. The generator picks a random unvisited neighbour, removes the shared wall and pushes the current cell onto a stack. At a dead end, it pops cells off the stack until it finds another direction to explore.

The key rule is that the generator only opens a passage into an unvisited cell. Each new cell joins the maze through one opening. That keeps the maze free of loops and leaves exactly one simple path between any two cells.

The animation uses `requestAnimationFrame` to show each step on an HTML canvas. During play, the movement handler checks the same wall data before letting you move.

## Run locally

Download the repository, extract it and open [index.html](index.html) in a browser. Keep [script.js](script.js) and [style.css](style.css) in the same folder. No build step or local server is required.

The game uses vanilla JavaScript. Google Fonts and Font Awesome load from the web for the typeface and refresh icon.

Created by Demir Muhammed Akbalikci.
