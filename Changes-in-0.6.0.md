# Overview

## Windows Support

velocity:core now supports Windows.

## Improved Stability

We now use the Meteor Command Line Tool with some additions to spawn mirrors.
This allows us to use the effort that the MDG puts into Meteor more effectively.

**Important:** After you upgrade your testing packages to versions that use velocity:core@0.6.0, you need to delete the directory `packages/tests-proxy` if it exists.

### Debugging Mirrors

You can now debug the server side of mirrors. This allows you to debug your server integration tests.

```bash
export VELOCITY_DEBUG_MIRROR=jasmine-server-integration
meteor
```

After the mirror has started you can connect to the web debugger by browsing to `http://localhost:8080/debug?port=5858`. This works exactly the same way as `meteor debug` for your main app. You can find more info in the [official Meteor documentation](http://docs.meteor.com/#/full/meteordebug).