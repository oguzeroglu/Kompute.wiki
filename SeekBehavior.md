# Demo

[This demo](https://oguzeroglu.github.io/kompute-demos-with-roygbiv/autonomousBattle/application.html) uses `SeekBehavior` combined with [AvoidBehavior](https://github.com/oguzeroglu/Kompute/wiki/AvoidBehavior) when the bots are switched to shooting mode.

# Definition
`SeekBehavior` makes a steerable goes to a target position with its maximum acceleration. This behavior always seeks a position in maximum acceleration, but never actually arrives there.

# Usage
```javascript
// create an instance of SeekBehavior
var seekBehavior = new Kompute.SeekBehavior();

// create a steerable at (0, 0, 0) of size (50, 50, 50)
var steerable = new Kompute.Steerable("steerable1", new Kompute.Vector3D(), new Kompute.Vector3D(50, 50, 50));

// set the max velocity and acceleration of steerable
steerable.maxSpeed = 1000;
steerable.maxAcceleration = 100;

// set SeekBehavior
steerable.setBehavior(seekBehavior);

// set a target position to steerable
steerable.setTargetPosition(new Kompute.Vector3D(100, 200, 300));
```