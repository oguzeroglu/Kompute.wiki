# Demo

[This demo](https://oguzeroglu.github.io/kompute-demos-with-roygbiv/autonomousBattle/application.html) uses `LookWhereYouAreGoingBehavior` to align the gun position as the bots are randomly moving through the map.

# Definition
Unlike other behaviors, `LookWhereYouAreGoingBehavior` behavior does not make a steerable move, but makes it face the direction it's moving.

# Usage
```javascript
// create a steerable
var steerable = new Kompute.Steerable("steerable1", new Kompute.Vector3D(700, 800, 900), new Kompute.Vector3D(10, 10, 10));

// create an instance of LookWhereYouAreGoingBehavior
var lookWhereYouAreGoingBehavior = new Kompute.LookWhereYouAreGoingBehavior();

// set the lookSpeed of the steerable.
// this is optional. default lookSpeed is 0.1
steerable.lookSpeed = 0.05;

// set the behavior
steerable.setBehavior(lookWhereYouAreGoingBehavior);
```