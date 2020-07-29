# Definition

`JumpDescriptor` describes how a steerable jumps between two points. The jump starts from `takeoffPosition` and ends in `landingPosition`. Steerable performs a run-up before the jump until the distance between the position of the steerable and `takeoffPosition` is less than `runupSatisfactionRadius`. The steerable then tries to match its speed with the calcualted jump speed. When the difference between the speed of the steerable and the calculated jump speed is less than `takeoffVelocitySatisfactionRadius` the target speed is considered to be achieved. After the run-up, the jump is performed when the distance between the steerables position and the `takeoffPosition` is less than `takeoffPositionSatisfactionRadius`.

# Usage

```javascript
// Steerable jumps at (100, 0, 0), lands at (150, 100, 0)
var jumpDescriptor = new Kompute.JumpDescriptor({
  takeoffPosition: new Kompute.Vector3D(100, 0, 0),
  landingPosition: new Kompute.Vector3D(150, 100, 0),
  runupSatisfactionRadius: 50,
  takeoffPositionSatisfactionRadius: 35,
  takeoffVelocitySatisfactionRadius: 20
});
```

# Visualising

JumpDescriptors may be visualised via `DebugHelper#visualiseJumpDescriptor` API. See [here](https://github.com/oguzeroglu/Kompute/wiki/Debugging#jumpdescriptors). 