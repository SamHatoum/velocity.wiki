0. Make sure your framework is supported in [main.js](https://github.com/xolvio/meteor-test-runner/blob/master/lib/main.js#L3) (see note 2)
1. Find all relevant files from `MeteorTestRunnerTestFiles` (e.g. `MeteorTestRunnerTestFiles.find({targetFramework: {$in: ["mocha-web"]}}).fetch()`) (see note 2)
2. When starting a test, call `Meteor.call('startTest', testId, framework, title)` (e.g. `Meteor.call('startTest', 'Leaderboard.givePoints.gives 5 points to the user', 'mocha-web', 'gives 5 points to the user')`)
4. When the test completed, call `Meteor.call('postResult', testId, result)` (e.g. `Meteor.call('postResult', 'Leaderboard.givePoints.gives 5 points to the user', 'pass')`)

_NOTES:_

1. _Future state: We can extract the FRAMEWORKS to a config file, much [like Karma does this](https://github.com/karma-runner/karma/blob/master/test/client/karma.conf.js#L6) so the user be able to check in an mtr.conf.js in the /test directory which would customize mtr for them._
2. _Future state: We should use subscribe instead of using find so that the runner does the filtering of those files instead of the framework._