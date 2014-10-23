Each test framework requires a package to be created to interface with the `velocity:core` package. The following steps are expressed in code in the boilerplate example below.

1. Register your framework using `Velocity.registerTestingFramework()`.<sup>1</sup>

2. Optionally, to declare a pending test result, call the DDP method `postResult` on the parent Meteor server with a `result` option of `'pending'`.

3. When a test is complete, call the DDP method `postResult` with a result of either `'passed'` or `'failed'`.

4. When all tests are complete, call the DDP method `completed` with one argument for the sole option of `framework`, containing your framework's name.

5. Find all relevant files from the `VelocityTestFiles` collection and copy them to the mirror.<sup>2</sup>

_NOTES:_

1. _Future state: We can extract the FRAMEWORKS to a config file, much [like Karma does this](https://github.com/karma-runner/karma/blob/master/test/client/karma.conf.js#L6) so the user be able to check in an mtr.conf.js in the /test directory which would customize mtr for them._
2. _Future state: We should use subscribe instead of using find so that the runner does the filtering of those files instead of the framework._

## Boilerplate Package

The following describes a guide for integrating a test framework into Velocity. 

**package.js**

```javascript
Package.describe({
  name: 'velocity-boilerplate',
  summary: ' /* Fill me in! */ ',
  version: '1.0.0',
  git: ' /* Fill me in! */ '
});

Npm.depends({
  'mkdirp': '0.5.0'
});

Package.onUse(function(api) {
  api.versionsFrom('METEOR@0.9.3.1');
  // Imply your test framework so that the app can use it as well
  // api.imply('some:testframework');
  // Although not strictly required, very nice
  api.use('coffeescript');
  // Check for latest version with `meteor show velocity:core`
  api.use('velocity:core@0.2.15', 'server');
  // Sample tests to make available
  api.addFiles('test/sample.js', 'server', {isAsset: true});
  // Main execution
  api.addFiles('lib/server.coffee', 'server');
});
```

**lib/server.coffee**

```coffee
# velocity-boilerplate
# Register test framework and perform tests if running in mirror

thisTitle = 'boilerplate' # Name of this testing framework
thisTestDir = 'boilerplate' # Expect tests to be in ./tests/thisTestDir

if process.env.NODE_ENV != 'development'
  return # Silently, skip tests on production

# Required modules
path = Npm.require 'path'
childProcess = Npm.require 'child_process'
mkdirp = Npm.require 'mkdirp'

# Global variables
ddpParentConnection = undefined

# Step 1. Register with Velocity
Velocity?.registerTestingFramework? thisTitle,
  # Load any .js or .coffee files from the test directory
  regex: thisTestDir + '/.+\\.(js|coffee|litcoffee|coffee\\.md)$'
  sampleTestGenerator: ->
    [
      # Describe each sample file to copy to app
      {
        path: thisTestDir + '/sample.js',
        contents: Assets.getText 'test/sample.js'
      }
    ]

# Run tests if in mirror
Meteor.startup ->
  if process.env.IS_MIRROR
    # Callback results and completed to parent Meteor instance over DDP
    ddpParentConnection = DDP.connect process.env.PARENT_URL
    runTests()

runTests = ->
  # This data would normally be output from your test framework and
  # need to be tranlated into a format suitable for the `postResult` method
  sampleTests = [
    {
      id: thisTitle + ':grandparent:ancestor1:unique name' # internal only
      name: 'unique name' # used by html-reporter
      framework: thisTitle
      isClient: true
      isServer: false
      ancestors: ['ancestor1', 'grandparent'] # used by html-reporter
    }
    {
      id: thisTitle + ':grandparent:ancestor1:second test'
      name: 'second test'
      framework: thisTitle
      isClient: true
      isServer: false
      ancestors: ['ancestor1', 'grandparent']
    }
  ]

  # Step 2. (optional) Mark each test as pending
  sampleTests.forEach (test) ->
    postData = _.clone test
    postData.result = 'pending'
    ddpParentConnection.call 'postResult', postData, (error) ->
      console.log error if error

  Meteor.setTimeout (->
    # Step 3. Mark each test as completed
    sampleTests.forEach (test) ->
      postData = _.clone test
      # Randomly pass each sample test
      passed = Math.random() > 0.5
      postData.result = if passed then 'passed' else 'failed'
      postData.time = 100 # Time in ms to complete the test
      if not passed
        # Optional Failure Fields
        postData.failureType = 'expect' # or 'assert'
        postData.failureMessage = 'Expected true not false'
        postData.failureStackTrace = 'Some long string not included here'
      ddpParentConnection.call 'postResult', postData, (error) ->
        console.log error if error

    # Step 4. Mark the entire package as complete
    ddpParentConnection.call 'completed',
      framework: thisTitle
  ), 2000

# Step 5. The following ensures that reactive code pushes keep the mirror server
# up to date (Copied from https://github.com/mad-eye/meteor-mocha-web/)
copyTestsToMirror = (file) ->
  Meteor.call "resetReports", {framework: thisTitle}, ->
    relativeDest = file.relativePath.split(path.sep).splice(1).join(path.sep)
    mirrorPath = path.join(process.env.PWD, ".meteor", "local", ".mirror")
    dest = path.join(mirrorPath, relativeDest)
    mkdirp.sync(dest)
    cmd = "cp " +  file.absolutePath + " " + dest
    childProcess.exec cmd, (err)->
      console.log err if err

Meteor.startup ->
  VelocityTestFiles?.find({targetFramework: thisTitle}).observe
    added: copyTestsToMirror,
    changed: copyTestsToMirror,
    removed: copyTestsToMirror
```

**test/sample.js**

```javascript
// Place sample tests here
// Coffeescript not used for this file because then all apps using
// this package would need the coffeescript package as well.
```