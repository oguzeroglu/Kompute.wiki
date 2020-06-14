# Visual Debugging

`DebugHelper` class helps programmers to visually debug their Kompute worlds. This class expects a [three.js](https://threejs.org/) constructor for 3D rendering.

## Entities

To visualise entities, their look direciton and speed:
```javascript
// create a DebugHelper instance
var debugHelper = new Kompute.DebugHelper(
  world, // refers to a Kompute.World instance in which we add our elements
  threeInstance, // refers to a THREE instance
  scene // refers to a THREE.Scene instance to do the rendering on
);

// actiave the debugHelper
debugHelper.activate();
```

## Paths

To visualise Paths:
```javascript
// create an instance of DebugHelper
var debugHelper = new Kompute.DebugHelper(world, threeInstance, scene);

// create a Path
var path = new Kompute.Path();
path.addWaypoint(new Kompute.Vector3D(100, 200, 300));

// visualise the Path using debugHelper
debugHelper.visualisePath(path);
```

## Graphs

To visualisa Graphs:
```javascript
// create an instance of DebugHelper
var debugHelper = new Kompute.DebugHelper(world, threeInstance, scene);

// create a Graph
var graph = new Kompute.Graph();

var v1 = new Kompute.Vector3D(10, 20, 30);
var v2 = new Kompute.Vector3D(30, 40, 50);

graph.addVertex(v1);
graph.addVertex(v2);

graph.addEdge(v1, v2);

// visualise the Graph
debugHelper.visualiseGraph(graph);
```

## Deactivating

Deactivating `DebugHelper`:
```javascript
debugHelper.deactivate();
```

# Logging
`logger` module logs the internal states of behaviors to console when activated. Note that this module is a singleton and does not need to be constructed.

Usage:
```javascript
// to enable
Kompute.logger.enable();

// to disable
Kompute.logger.disable();
```