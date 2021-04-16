Welcome to the TangoFramework wiki! This goes over all the features and necessary steps to get the framework working!

Firstly, you need to setup the framework. You can do this by adding a new ModuleScript to ServerScriptService and naming it "TangoFramework". Then you need to copy and past the [actual framework](https://github.com/Towren/TangoFramework/blob/main/framework.lua) into the ModuleScript. For any scripts you intend to use the framework in, you need to make sure you add `local Tango = require(game.ServerScriptService.TangoFramework)` at the top of every script.

Features:
`Tango.fireServer(EVENT)`

`Tango.fireClient(EVENT, PLAYER)`

`Tango.fireAllClients(EVENT)`

`Tango.tween(PART, GOAL, DURATION, EASINGDIRECTION, EASINGSTYLE)`

`Tango.getService(SERVICENAME)`