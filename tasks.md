### Phase 1: Project Setup

* [x] **Create index.html**: Scaffold the HTML file with a `<canvas id="renderCanvas">` element styled to fill the viewport.
* [x] **Add CDN Scripts**: Include Babylon.js 6.45.0 and babylonjs-loaders CDN `<script>` tags before the game script.
* [x] **Initialize Engine & Scene**: Wire up `new BABYLON.Engine(canvas, true)`, create a scene, add a camera, and start `engine.runRenderLoop()`.
* [ ] **Configure GitHub Pages**: Push to the repo and confirm the static site loads without errors at the Pages URL.

### Phase 2: Maze & World

* [ ] **Define Maze Grid**: Build the 2D array representing walls, open corridors, pellet positions, power pellet positions, and the ghost house.
* [ ] **Render Maze Walls**: Iterate the grid and spawn `MeshBuilder.CreateBox` meshes for each wall tile with appropriate materials.
* [ ] **Place Pellets & Power Pellets**: Spawn sphere meshes for each pellet cell; use a distinct size/color for the four power pellets.

### Phase 3: Pacman & Controls

* [ ] **Create Pacman Mesh**: Add a sphere mesh for Pacman with a yellow material; position it at the classic start tile.
* [ ] **Implement Arrow-Key Movement**: Listen for `keydown` events; buffer the requested direction and apply it at each tile boundary.
* [ ] **Wall Collision Detection**: Before moving, check the target tile in the grid; block movement into wall cells.
* [ ] **Pellet Consumption**: On entering a pellet tile, remove that mesh, increment score, and update the pellet count.

### Phase 4: Ghosts & AI

* [ ] **Create Ghost Meshes**: Spawn four colored sphere meshes (red, pink, cyan, orange) starting inside the ghost house.
* [ ] **Implement Ghost Exit Logic**: Release ghosts from the house on a timer after game start.
* [ ] **Basic Ghost AI**: Implement scatter/chase mode alternation; in chase mode, Blinky targets Pacman's current tile directly.
* [ ] **Ghost–Pacman Collision**: On overlap in normal mode, decrement lives and reset positions; trigger "Game Over" at 0 lives.
* [ ] **Frightened Mode**: On power pellet eat, set all ghosts to frightened (blue material, half speed) for 7 seconds; eating a frightened ghost awards bonus points.

### Phase 5: Scoring & Polish

* [ ] **GUI Overlay**: Use `BABYLON.GUI.AdvancedDynamicTexture` to display the current score and remaining lives on screen.
* [ ] **Level Clear Condition**: Detect when all pellets are eaten; display "Level Clear" and reset the maze at increased speed.
* [ ] **Tunnel Wrap**: When Pacman exits the left or right tunnel tile, teleport it to the opposite side.
* [ ] **Functional Verification**: Play through a full game, confirm scoring, ghost behavior, level clear, and game over all work correctly.
