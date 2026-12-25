# 4 in a Row 3D

An interactive 3D wooden **4 in a Row** (Score Four) game built as a single zero-dependency HTML file with self-contained WebGL shaders and procedural wood grain.

## Features

- **Tactile wooden 3D board:** Chamfered honey-oak base, 16 birch dowel pegs with drilled socket collars, and 32 light maple + 32 dark walnut slightly oblate wooden beads with procedural wood grain, studio 3-point lighting, and soft contact shadows.
- **Smooth camera controls:** Full orbit/rotate, pan, and zoom with mouse, touch, or keyboard, plus a **Spread** view that expands the 4×4×4 grid to inspect interior layers easily.
- **Complete 4×4×4 rules:** All **76** winning lines (axis-aligned, planar diagonals, and space diagonals) with a glowing golden highlight beam on the winning four beads.
- **Play modes:** Local **2 Players** pass-and-play or **vs AI** with **Casual**, **Smart**, and **Master** alpha-beta difficulty levels.
- **Polish & accessibility:** Hover ghost preview bead with peg coordinates (`A1–D4 · Level X/4`), gravity drop animation with micro-bounce, synthesized Web Audio wooden clack sound effects, undo, and automatic light/dark theme support via `prefers-color-scheme`.

## Controls

| Action | Mouse / Touch | Keyboard |
| --- | --- | --- |
| **Rotate / Orbit** | Left-drag (1-finger drag) | `Arrow` keys / `W` `A` `S` `D` |
| **Pan** | Right-drag, middle-drag, `Shift` + Left-drag, **Pan** toggle, or 2-finger drag | `Shift` + `Arrow` / `W` `A` `S` `D` |
| **Zoom** | Scroll wheel, `−` / `+` buttons, or 2-finger pinch | `+` / `−` |
| **Drop bead** | Click / tap a peg | — |
| **Spread view** | **Spread** button | `E` |
| **Reset camera** | **Reset** button | `R` |
| **Undo move** | **Undo** button | `Z` |

## Quick Start

Zero build step and zero external dependencies:

1. Open `index.html` directly in any modern WebGL-capable browser.
2. Or deploy directly with **GitHub Pages** from the `main` branch root.
