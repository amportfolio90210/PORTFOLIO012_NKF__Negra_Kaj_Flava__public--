# PORTFOLIO012_NKF__Negra_Kaj_Flava__public--

{ ISKCON 2025 => Aug and Sep entries for password }

TL;DR - The Cube Tac Toe game.

[+]
# Cube Tac Toe

A two-player browser game that combines a 3x3 Rubik's-style cube with Tic Tac Toe. Players mark the white stickers of a black cube with X or O, then twist one layer. The first player to get three in a row on any face wins.

Live version: https://claude.ai/artifact/XAg6mVA62SqCRqamexC9Xc

## Running it

The whole game is one file, `cube-tac-toe.html`. Open it in any modern browser. Nothing needs to be installed or built.

It needs an internet connection on first load, because it fetches:
- [three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) from cdnjs, for the 3D cube
- the Rubik typeface from Google Fonts. If the font doesn't load, the page uses the system font instead.

## Rules

1. Player 1 plays **X** and Player 2 plays **O**. Every sticker starts out white.
2. On your turn, place your mark on any empty sticker, on any face.
3. Then make **exactly one** standard cube move. Your turn ends when the layer stops turning.
4. Wins are checked **only after the move**, never right after a mark is placed. You win with three of your marks in a row, column or diagonal on a single face.
5. A move can line up your opponent's marks. If it does, your opponent wins.
6. If one move gives both players a row, the game is a draw. The game is also a draw if all 54 stickers are marked and nobody has a row.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Rotate the whole cube to look around | Drag the cube | Arrow keys (with the cube focused) |
| Place a mark | Click or tap an empty sticker | – |
| Turn a face clockwise | `U` `D` `L` `R` `F` `B` buttons | `U` `D` `L` `R` `F` `B` |
| Turn a face counter-clockwise | `U′` … `B′` buttons | Shift + letter |
| Half turn | `U2` … `B2` buttons | – |
| Undo the last action | **Undo** | Ctrl+Z |
| Start a new game (scores are kept) | **New game** / **Play again** | – |
| Return the camera to the default angle | **Reset view** | – |

Move notation follows standard cube notation, in the cube's own frame: U = up, D = down, L = left, R = right, F = front, B = back. A plain letter turns that face clockwise as you look straight at it. Black letter badges float beside each face so you can tell which face is which after rotating the cube. Pointing at a move button highlights the layer it will turn.

## Features

- A 3D cube with 26 pieces and 54 stickers, rendered with three.js and turned with smooth layer animations. If your system is set to reduce motion, turns happen instantly.
- A two-step turn indicator (place a mark, then turn a layer). Move buttons stay locked until a mark has been placed.
- A faint preview of your mark when you hover over an empty sticker, and a small dot on the most recently placed mark.
- Winning rows are filled with the winner's colour, and a banner names the face.
- A win count for each player and a draw count, kept across games.
- Undo that goes back through every placement and move.
- The page opens on an example game a few turns in. Press **New game** to start from a blank cube.
- The layout adapts to phones: the cube is shown on top with the controls below.

## How it works

- **Cube model.** Each of the 26 visible pieces is a `THREE.Group` with a black body and one sticker plane for each outward face. Each sticker has its own canvas texture, which is redrawn whenever its mark or highlight changes.
- **Layer turns.** A move selects the pieces whose position on the turning axis matches the face (for example, `x = +1` for R) and rotates their positions and orientations around that axis. When the turn ends, positions are rounded to whole numbers and the rotation is snapped to exact 90° steps, so small rounding errors never build up.
- **Win detection.** After each move, the game works out where every sticker now sits and which way it faces. It groups the stickers into the six faces and checks the 8 possible lines on each face (3 rows, 3 columns and 2 diagonals) for X and for O.
- **Undo.** Before every action, the game saves a copy of all piece positions, all marks and the game state, and Undo restores the latest copy.

## Files

| File | Purpose |
|---|---|
| `cube-tac-toe.html` | The complete game (HTML, CSS and JavaScript in one file) |
| `README.md` | This file |

[+]
