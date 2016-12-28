Few words about threejs, ami and XTK

# Basics

## THREE.JS

### WebGL Renderer
Manages all the rendering, at the GPU level. Many properties can be tweaked. It allows us to render a **scene**.

Typical usage:
```
// Get container in the DOM
var container = document.getElementById('container');

// Create renderer
var renderer = new THREE.WebGLRenderer({
  antialias: true
});
renderer.setSize(container.clientWidth, container.clientHeight);
renderer.setClearColor(0x2196F3, 1);

// Attach renderer to the DOM
container.appendChild(renderer0.domElement);

...
// Render a scene
renderer.render(scene, camera);
...
```

[Official documentation](https://threejs.org/docs/#Reference/Renderers/WebGLRenderer)

[Create a scene](https://threejs.org/docs/#Manual/Introduction/Creating_a_scene)

### Scene
Contains all elements to be rendered.
### Camera
### Interactor
## AMI
### Parsers
### Loaders
### Models
### Helpers