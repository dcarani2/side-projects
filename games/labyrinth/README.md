# Labyrinth

A first-person maze game in the style of old point-and-click adventures: grainy, torchlit, seen through your own hands. One hand holds a torch, the other a map that draws itself as you walk. It also has a builder for designing mazes by hand, with math, or with classic maze algorithms.

**Started:** October 2026, with AI assistance (Claude).
**Status:** playable prototype.
**Play it:** [dcarani2.github.io/side-projects/games/labyrinth](https://dcarani2.github.io/side-projects/games/labyrinth/), or open `index.html` in a browser; no install or build step.

## Why

Most maze games generate mazes with standard algorithms. The idea here is the opposite: design mazes creatively, including with math, so they resist the usual tricks like following one wall.

## Playing

- **Step ring:** eight squares around your feet, locked to the direction you face. Tap or click one to step; hold to keep walking. Squares turn red when a wall blocks the step and amber when the step will slide along a wall.
- **Keyboard:** W A S D step, and pairs like W+A step diagonally. Q E Z C step diagonally on their own. `[` and `]` turn 45°. M raises the map; P toggles the pen.
- **Mouse:** moving the cursor off-centre turns toward that side; holding the button corners at a steady speed.
- **Touch:** tap the floor or ring to step, drag to look.
- **Dark corridors:** some passages are pitch black, so you have to rely on the step ring.
- **Look:** switches between coarse, medium and fine pixel size.

## Building

- **Paint:** walls, floor, dark cells and the start position, with undo and redo. Floor that can't be reached from the start is tinted.
- **Math:** fill a region from an expression of `x`, `y`, distance and angle, plus seeded noise. Presets include percolation at the critical threshold, a Sierpinski sieve, spirals and concentric rings with gates.
- **Generate:** recursive backtracker, Prim, Kruskal, Wilson, recursive division and cellular caves, with a "braid" setting that turns dead ends into loops.
- **Maps:** save, load, and export or import maps as text.

The builder reports how much floor is reachable, how many dead ends there are, and how many loops.

## How it's built

One HTML file. The 3D view is a raycaster drawing into a small canvas, then scaled up with pixelated rendering, with per-cell torch and sconce lighting, dithering, film grain and a vignette. Walking uses small sub-steps that push the player out of walls along the contact surface, which is what lets steps slide along walls and round corners.

## What's left

- Themed mazes beyond the castle dungeon: jungle, corn field, "backrooms", Venetian canals
- An optional mild-horror mode and adjustable difficulty
- A goal or exit condition (there's no win state yet)
- Sound beyond footsteps
