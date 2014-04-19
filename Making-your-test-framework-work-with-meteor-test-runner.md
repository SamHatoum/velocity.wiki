0. Make sure your framework is supported in [main.js](https://github.com/xolvio/meteor-test-runner/blob/master/lib/main.js#L3)
1. Find all relevant files from `MeteorTestRunnerTestFiles` (e.g. `MeteorTestRunnerTestFiles.find({targetFramework: {$in: ["mocha-web"]}}).fetch()`)
2. When starting a test, call `Meteor.call('startTest', testId, framework, title)` (e.g. `Meteor.call('startTest', 'Leaderboard.givePoints.gives 5 points to the user', 'mocha-web', 'gives 5 points to the user')`)
4. When the test completed, call `Meteor.call('postResult', testId, result)` (e.g. `Meteor.call('postResult', 'Leaderboard.givePoints.gives 5 points to the user', 'pass')`)

_NOTES:_

_We should use subscribe instead of using find in point 2 above, so that the runner does the filtering of those files instead of the framework._