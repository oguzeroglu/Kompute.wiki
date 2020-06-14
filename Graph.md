# Definition

`Graph` is a `Kompute` implementation of the [Graph data structure](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)). Kompute Graphs are implemented as directed graph and weights of the edges are calculated based on the distance between two vertices. `Graphs` may be consumed via [RandomPathBehavior](https://github.com/oguzeroglu/Kompute/wiki/RandomPathBehavior).

# Usage

```javascript
// create an instance of Graph
var graph = new Kompute.Graph();

// define vertices
var vertex1 = new Kompute.Vector3D(10, 20, 30);
var vertex2 = new Kompute.Vector3D(40, 50, 60);

// insert vertices into Graph
graph.addVertex(vertex1);
graph.addVertex(vertex2);

// add an egde from vertex1 to vertex2
// The weight of this edge would be the distance between vertex1 and vertex2
graph.addEdge(vertex1, vertex2);
```

`Graphs` are designed to be used by a single steerable. **In order to use the same graph for multiple steerables, they should be cloned first**:

```javascript
// The clonedGraph may be consumed by another Steerable via RandomPathBehavior or manually.
var clonedGraph = graph.clone();
```

# Inserting into the World
`Graphs` need to be inserted into the world in order to be properly consumed by the [RandomPathBehavior](https://github.com/oguzeroglu/Kompute/wiki/RandomPathBehavior). This is a must because of the performance optimisations for `findClosestVertexToPoint` API used by the `RandomPathBehavior`.

```javascript
// create a World
var world = new Kompute.World(1000, 1000, 1000, 10);

// insert the Graph into the World
world.insertGraph(graph);
```

# Visualising
Graphs may be visualised for debugging purposes via DebugHelper. See [here](https://github.com/oguzeroglu/Kompute/wiki/Debugging#graphs).