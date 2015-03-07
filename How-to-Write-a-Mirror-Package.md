The only interface a mirror package needs to implement, is the `Velocity.Mirror.start` method. Here's how:

```javascript
  _.extend(Velocity.Mirror, {

    start: function() {

      // do what you need to do to start your mirror here

      // let Velocity know the mirror is starting up
      Meteor.call('velocity/mirrors/init', {
        mirrorId: opts.env.MIRROR_ID,
        port: opts.env.PORT,
        mongoUrl: opts.env.MONGO_URL,
        rootUrl: opts.env.ROOT_URL,
        type: MIRROR_TYPE
      }, {
        something: 'you can add as much additional info',
        somethingElse: 'to the mirror metadata collection as you like',
      });

    }

  });

```

Check out the [node-soft-mirror](https://github.com/meteor-velocity/node-soft-mirror) package for reference.


The process around mirrors in Velocity is as follows:

1. A framework requests a mirror from Velocity using the meteor method 
`velocity/mirrors/request`
which will returns a mirrorId and kicks off:

2. `Velocity.Mirrors.start`
This is what you implemented above. Velocity will do nothing until the package calls this meteor method:
`velocity/mirrors/init`
This call creates a new entry in the VelocityMirrors collection that contains the mirrorId from above, some metadata about the mirror, and also a `state` attribute that is set to `starting`

3. Velocity contains a file called mirrorRegistar that will only run on a mirror, and this will call this meteor method when the mirror starts up:
`velocity/mirrors/register`
The register method updates the VelocityMirrors for the said mirror and sets the `state` to `ready`. 

4. Frameworks implement code that looks like this:
```javascript
var mirrorId = Meteor.call('velocity/mirrors/request', {
  framework: 'myFramework'
});

VelocityMirrors.find({_id: mirrorId, state: 'ready'}).observe({
  added: watch,
  changed: watch
});

var watch = function (mirror) {
  VelocityTestFiles.find({targetFramework: FRAMEWORK_NAME}).observe({
    added: _doSomething,
    removed: _doSomething,
    changed: _doSomething
  });
};
```
