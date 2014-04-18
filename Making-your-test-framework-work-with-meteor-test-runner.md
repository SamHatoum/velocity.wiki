0. Make sure your framework is supported in [main.js](https://github.com/xolvio/meteor-test-runner/blob/master/lib/main.js#L3)
1. Find all relevant files from `__MTR_TESTS__` (e.g. `__MTR_TESTS__.find({targetFramework: {$in: ["mocha-web"]}}).fetch()`)
2. Mark start timestamp on `__MTR_TESTS__` (expose Meteor method for this?)
3. Run tests writing output to `__MTR_REPORTS__` (what does a MTR report document look like?)
4. Mark stop timestamp on `__MTR_TESTS__`