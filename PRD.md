# Product Requirements Document (PRD): Babylon.js Pacman Game

## 1. Overview
The goal is to build a browser-based Pacman clone using Babylon.js 6.45.0, deployed via GitHub Pages. The game replicates classic Pacman gameplay with a standard maze, arrow-key controls, pellets, ghosts, and scoring.

## 2. Technical Stack
- **Language:** HTML5 / Vanilla JavaScript
- **Rendering Engine:** Babylon.js 6.45.0 (CDN)
- **Loader:** babylonjs-loaders 6.45.0 (CDN, for optional 3D assets)
- **Hosting:** GitHub Pages (static site, no build step)
- **Minimum Requirements:**
    - A single `index.html` entry point.
    - A `<canvas id="renderCanvas">` element sized to fill the viewport.
    - Engine initialized with `new BABYLON.Engine(canvas, true)` and `engine.runRenderLoop()`.

## 3. Functional Requirements

### 3.1 Game World
- The maze replicates the classic Pacman layout using a grid data structure (2D array).
- Walls, pellets, and power pellets are derived from that grid.
- The maze renders as flat box meshes inside a top-down orthographic or perspective scene.

### 3.2 Player Controls
- **Arrow keys** move Pacman: Up, Down, Left, Right.
- Input is buffered so a queued direction takes effect at the next valid tile boundary.
- Pacman wraps through the tunnel exits on the left and right sides of the maze.

### 3.3 Pellets & Power Pellets
- Standard pellets fill all open corridors at game start (240 total, matching classic layout).
- Four power pellets appear at the classic corner positions.
- Eating a power pellet puts all ghosts into frightened mode for 7 seconds.

### 3.4 Ghosts
- Four ghosts (Blinky, Pinky, Inky, Clyde) spawn from the ghost house.
- Each ghost uses a simplified AI (scatter / chase alternation on a timer).
- In frightened mode, ghosts move at half speed and can be eaten for bonus points.
- Ghost collision with Pacman in normal mode removes one life; at 0 lives, game over.

### 3.5 Scoring & UI
- Pellet: 10 points. Power pellet: 50 points.
- Ghost eaten (frightened): 200, 400, 800, 1600 per chain.
- Score and remaining lives are displayed as a 2D GUI overlay using `BABYLON.GUI`.
- Clearing all pellets advances to the next level (speed increase only for v1).

## 4. User Stories
- **As a player**, I want to move Pacman with arrow keys so that I can navigate the maze.
- **As a player**, I want ghosts to chase me so that the game is challenging.
- **As a player**, I want a score displayed so that I can track my progress.

## 5. Success Criteria / Acceptance Tests
1. **Render Test:** Opening `index.html` (or the GitHub Pages URL) loads the maze with no console errors.
2. **Movement Test:** Arrow keys move Pacman tile-by-tile; walls block movement correctly.
3. **Pellet Test:** Pacman eating all pellets triggers a "Level Clear" state.
4. **Ghost Test:** Ghost collision in normal mode decrements lives; at 0, "Game Over" displays.
5. **Power Pellet Test:** Eating a power pellet switches all ghosts to frightened mode visually.
6. **Deploy Test:** The game loads and plays correctly from the GitHub Pages URL.

## 6. Implementation Notes
- All game logic runs inside `engine.runRenderLoop()` using a delta-time accumulator for frame-rate-independent movement.
- Use `BABYLON.MeshBuilder.CreateBox` for maze walls and `BABYLON.MeshBuilder.CreateSphere` for Pacman and pellets.
- The CDN scripts must load before the inline `<script>` block that initializes the engine.
- No bundler or npm is required; the project is a self-contained static HTML file or small file set.
