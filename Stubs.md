## What is a stub

A stub is an object that has the same API as the real object but without state and functionality.
They are used for unit testing to isolate the code under test from dependencies.

### Advantages

* No dependecy state is shared between tests. The tests can't influence each other.
* The unit tests run faster because slow dependencies like a database, connection or filessystem are stubbed out.

## How to create a package stub

The goal is that the stub has the same API. But the methods should not have any side effects.
Most of the time the stub methods just return a default value of the expected type.
We will now go through an example. I will describe my strategies how to create a stubbed version of iron-router.

__The three steps to successfully create a stub of a package are:__

1. Search the documentation for the API of the package.
2. Read about the API of the package.
3. Create the stub for the package.

### Step 1: Search the documentation

I start on the [Atmosphere package page](http://atmospherejs.com/package/iron-router) of iron-router. There I click on the [GitHub button](https://github.com/EventedMind/iron-router/). In the readme it is stated that the full documentation is in [DOCS.md](https://github.com/EventedMind/iron-router/blob/devel/DOCS.md).

Also the [package.js](https://github.com/EventedMind/iron-router/blob/devel/package.js) file has useful information about the exported global variables of the package.

### Step 2: Read about the API

Look for information about object types and methods and their return types. You don't have to read about what the methods do, to be able to create a stub.

### Step 3: Create the stub

#### Start with the exported globals

In the [package.js](https://github.com/EventedMind/iron-router/blob/devel/package.js) you will find calls to `api.export`. Create global objects for all exported globals (exclude the ones with `{testOnly: true}`).

```javascript
RouteController = {}

Route = {}

Router = {}

IronLocation = {}
```

#### Add method stubs

I will add the methods for Router in this steps. First of all you will need a function that does nothing.

```javascript
var noop = function () {}

Router = {}
```

(noop stands for no operation)

Now I will scan the [source code of Router](https://github.com/EventedMind/iron-router/blob/devel/lib/router.js]) for all method names.

```javascript
var noop = function () {}

Router = function () {
  // Add value properties here with this
}

Router.prototype = {
  // TODO: Add methods
}
```