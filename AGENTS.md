# AGENTS.md

Pac-Man clone (MVP) in vanilla JS/HTML/CSS. No build system, package manager, tests, linter, or CI — do not invent `npm`/test commands.

## Run and verify

- Open `src/index.html` directly in a browser (works over `file://`), or serve it statically: `python3 -m http.server 8000 --directory src`.
- Verification is manual: click Start, move with arrow keys, eat dots, collide with ghosts, check win/lose overlay and restart.

## How the code is wired

- `src/index.html` loads four classic scripts in strict order: `maze.js` → `game.js` → `render.js` → `main.js`. There are no ES modules or bundler.
- Files communicate through globals set on `window`: `MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`, `createGame`, `update`, `DIRS`, `draw`. A new script must be added to `index.html` in a valid order and expose what others need on `window`.
- `maze.js` defines the maze as 31 strings of 28 chars and parses it to the numeric `MAZE`. `MAZE` is pristine; `createGame()` deep-copies it into `game.grid`. Never mutate `MAZE` directly.
- Tile codes: `1` wall, `2` dot, `3` ghost-pen door (blocks Pac-Man, passable by ghosts), `0` empty.
- `game.js` owns state/rules and movement. `render.js` is drawing only and must read `game.grid` (not `MAZE`) so eaten dots disappear. `main.js` owns the `requestAnimationFrame` loop, keyboard, and overlays.

## Non-obvious constraints

- Canvas is `560x620` and the maze is 28x31 cells at `TILE = 20` in `render.js`. If maze dimensions change, update `<canvas width/height>` in `index.html` and `#game-wrap` in `src/css/style.css`.
- Actor positions are fractional tile coordinates. Turns, dot eating, and ghost decisions only happen on integer-aligned cells (`aligned()`, epsilon `1e-3`).
- Speeds are unit fractions (`PACMAN_SPEED = 0.125`, `GHOST_SPEED = 0.1`) so actors land exactly on cells every 8/10 frames. Changing them to arbitrary values breaks turning and dot consumption.
- Row `TUNNEL_ROW` (14) wraps horizontally; positions are wrapped in `wrapTunnel`.
- The overlay is rebuilt with `innerHTML` on win/loss, so the initial `actionBtn` reference goes stale; click handlers are reattached inside `showOverlay()`. Preserve this or refactor it carefully.

## Conventions

- Comments, UI copy, and README are in Spanish. Keep new user-facing text and comments in Spanish.
- Deliberate non-standard spacing throughout JS: spaces inside parentheses/brackets, e.g. `if ( x )`, `grid[ y ][ x ]`, `fn( a, b )`. Also 2-space indent, single quotes, semicolons. Match it instead of reformatting.
- Stay dependency-free (vanilla JS/HTML/CSS) unless asked otherwise.
- README mentions "Spec Driven Development" but there is no spec directory or spec files yet; do not assume one exists.
