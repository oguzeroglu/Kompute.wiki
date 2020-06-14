# Definition

`Path` represents a set of waypoints ([Vector3D](https://github.com/oguzeroglu/Kompute/wiki/Vector3D)) to be consumed by [PathFollowingBehavior](https://github.com/oguzeroglu/Kompute/wiki/PathFollowingBehavior) or [RandomWaypointBehavior](https://github.com/oguzeroglu/Kompute/wiki/RandomWaypointBehavior). `rewind` parameter may be used to make the `PathFollowingBehavior` go back when the path is finished. For instance considering a path of following structure:
```
A -> B -> C
```
the movement if `rewind` is set to `true` would be:
```
A -> B -> C -> B -> A
```
`loop` parameter may be used to prevent a `Path` from finishing. Considering the same example path, the movement if `loop` is set to `true` would be (considering `rewind` parameter is `false`):
```
A -> B -> C -> A -> B -> C -> A -> B -> C ...
```

**Paths are designed to be consumed by a single steerable, that's why it is suggested not to share `PathFollowingBehavior` between multiple steerables.**

# Usage

```javascript
// create a Path
var path = new Kompute.Path();

// add waypoints
path.addWaypoint(new Kompute.Path(100, 200, 300));
path.addWaypoint(new Kompute.Path(300, 200, 300));
path.addWaypoint(new Kompute.Path(500, 200, 300));
```
