# Demo

[This demo](https://oguzeroglu.github.io/kompute-demos-with-roygbiv/autonomousBattle/application.html) uses a `BlendedSteeringBehavior` of [AvoidBehavior](https://github.com/oguzeroglu/Kompute/wiki/AvoidBehavior) and [SeekBehavior](https://github.com/oguzeroglu/Kompute/wiki/SeekBehavior) when the bots are switched to shooting mode.

# Definition
`BlendedSteeringBehavior` iterates through all the behaviors passed as parameter, sums up all their requested accelerations by applying their weights.

# Usage
```javascript
// create a list of behaviors we'd like to combine with their weights
var list = [ 
  {behavior: new Kompute.SteeringBehavior(), weight: 10}, 
  {behavior: new Kompute.SteeringBehavior(), weight: 50}, 
  {behavior: new Kompute.SteeringBehavior(), weight: 1} 
];

// create an instance of BlendedSteeringBehavior
var blendedSteeringBehavior = new Kompute.BlendedSteeringBehavior(list);

// create a steerable
var steerable = new Kompute.Steerable("steerable1", new Kompute.Vector3D(), new Kompute.Vector3D(10, 10, 10));

// set behavior
steerable.setBehavior(blendedSteeringBehavior);
```