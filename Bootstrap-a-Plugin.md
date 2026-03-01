# Bootstrap a Plugin

"Bootstrapping a plugin" with ByteLib just means setting up your plugin to use ByteLib. Because Paper Plugins are loaded a special way, you must configure some aspects of your plugin manually.

To get started with ByteLib, you must do the following steps:

1. Create a `paper-plugin.yml` and list ByteLib's boostraper and loader classes
2. Extend `ByteLibPlugin` on your main class (It can remain empty, and is recommended)
3. Create a Google Guice module to register your plugin's dependencies and hook up DI
4. Create one or more Lifecycle classes to do work during the `onLoad`, `onEnable`, and `onDisable` Paper lifecycles
5. Create a wiring class to hook it all together

## Bootstrapping in Detail

1. Create a `paper-plugin.yml` in your `src/main/resources` folder (Example from DimensionPause below)

  ```yaml
  name: DimensionPause
  version: "2.0.0"
  main: org.reprogle.dimensionpause.DimensionPausePlugin
  api-version: "1.21"

  bootstrapper: org.reprogle.bytelib.BytePluginBootstrap
  loader: org.reprogle.bytelib.BytePluginLoader
  ```

The `bootstrapper` in a Paper Plugin allows you to change the way your plugin is initialized, allowing you to pass values into your plugin constructor. In ByteLib, the `bootstrapper` is responsible for configuring all the internal Guice modules, injecting dependencies, and more. The ByteLib bootstrapper requires the main class of your plugin to extend `ByteLibPlugin`, which will be done in the next step. 

The `loader` in a Paper Plugin allows the creation of an expected/dynamic environment for your plugin to load into. According to Paper's docs, this only applies to creating the expected classpath for the plugin, e.g. supplying external libraries to the plugin. As of now, ByteLib's loader only adds the BoostedYAML and Google Guice dependencies into the plugin's classpath. It is _not_ configurable yet, but plans to make this configurable in the future are in the works. 

ByteLib's loader _is not mandatory_ as long as you ensure your plugin's loader loads the necessary dependencies itself. However, for most developers, it's recommended to use it anyway.

2. Extend `ByteLibPlugin` in your main class

```java
public final class DimensionPausePlugin extends ByteLibPlugin {
    @Inject
    public DimensionPausePlugin(Injector injector, PluginMeta meta, Path dataDir, ComponentLogger logger) {
        super(injector, meta, dataDir, logger);
    }
}
```

> [!IMPORTANT]
> It is **crucial** that you **do not inject** `Plugin`, `JavaPlugin`, or your plugin's main class when you need access to the `Plugin` instance. While ByteLib binds those classes to the `ByteLibPlugin` instance, it cannot be guaranteed that Guice will not inject those classes, anyway. Therefore, whenever you need access to the Paper `Plugin` object, **inject `ByteLibPlugin`**!!

3. Create a Module which is used to configure Guice bindings (Example from DimensionPause)

```java
public final class DimensionPauseModule extends AbstractModule {

    @Override
    protected void configure() {
        // Core services
        bind(CommandFeedback.class).in(Singleton.class);

        // Subcommands
        Multibinder<SubCommand> subcommandBinder = Multibinder.newSetBinder(binder(), SubCommand.class);
        subcommandBinder.addBinding().to(Reload.class);
        subcommandBinder.addBinding().to(State.class);
        subcommandBinder.addBinding().to(Toggle.class);

        // Lifecycle hooks
        Multibinder<PluginLifecycle> lifecycles = Multibinder.newSetBinder(binder(), PluginLifecycle.class);
        lifecycles.addBinding().to(DimensionPauseLifecycle.class);

        // Commands
        Multibinder.newSetBinder(binder(), CommandRegistration.class)
                .addBinding()
                .to(DPCommandRegistration.class);
    }
}
```

4. Create at least one Lifecycle class, which contains the standard `onEnable`, `onLoad`, and `onDisable` methods.
   Ensure this implements `PluginLifecycle`

```java
public class DimensionPauseLifecycle implements PluginLifecycle {
    private final ComponentLogger logger;

    @Inject
    public DimensionPauseLifecycle(ComponentLogger logger) {
        this.logger = logger;
    }

    @Override
    public void onEnable() {
        logger.info("Dimension Pause has been loaded");
    }

    @Override
    public void onDisable() {
        logger.info("Dimension Pause is shutting down");
    }
}
```

5. Wire up Guice using one of three conventions:

```java
// Create a class named `[MainClass]Wiring.class` and implement PluginWiring
// Ensure it returns your Module you made in step 3
public static class DimensionPauseWiring implements PluginWiring {
    @Override
    public List<Module> modules(PluginMeta meta, Path dataDir, ComponentLogger logger) {
        return List.of(
                new DimensionPauseModule()
        );
    }
}

//
// OR
//
// Nest a `Wiring` class in your plugin's main class
public final class DimensionPausePlugin extends ByteLibPlugin {

    @Inject
    public DimensionPausePlugin(Injector injector, PluginMeta meta, Path dataDir, ComponentLogger logger) {
        super(injector, meta, dataDir, logger);
    }

    @SuppressWarnings("unused")
    public static class Wiring implements PluginWiring {
        @Override
        public List<Module> modules(PluginMeta meta, Path dataDir, ComponentLogger logger) {
            return List.of(
                    new DimensionPauseModule()
            );
        }
    }
}

//
// OR
//
// Create a class that implements PluginWiring, and allow the `ServiceLoader` to attempt to locate it (Not recommended)
public static class PluginWiringSetup extends PluginWiring {
    @Override
    public List<Module> modules(PluginMeta meta, Path dataDir, ComponentLogger logger) {
        return List.of(
                new DimensionPauseModule()
        );
    }
}
```

If this seems complex, it's because it is. If DI wasn't involved, this would be much easier,
but DI provides the immediate benefit of decoupling your code, making it easier to develop.
