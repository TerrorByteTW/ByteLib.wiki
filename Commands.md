# Commands
This API is currently very poorly designed as I'm still improving it. Currently, you must create a class which implements `CommandRegistration` from ByteLib. This class requires implementing the `register()` method, which is called during Plugin Bootstrap. Registering your Brigadier commands is done here. From this point on, it's up to you to handle this process.

Internally, ByteLib utilizes its own `PluginLifecycle` API surface and creates a lifecycle class called `CommandsLifecycle` which registers each command during `onEnable()`. 

ByteLib's Commands API will continue to improve over time, and better documentation will follow.