# Requirements

Create a Babylon.js game configured with:

```html
<!-- Babylon.js Core -->
  <script src="https://cdn.jsdelivr.net/npm/babylonjs@6.45.0/babylon.js"></script>
  <!-- Optional Loaders for glTF/3D models -->
  <script src="https://cdn.jsdelivr.net/npm/babylonjs-loaders@6.45.0/babylonjs.loaders.min.js"></script>
  
  <script>
    const canvas = document.getElementById("renderCanvas");
    const engine = new BABYLON.Engine(canvas, true);
    // Create scene and start engine.runRenderLoop()
  </script>
```

The game should be a replica of Pacman, with standard arrow-key controls.
This will be loaded into Git Pages for running.

