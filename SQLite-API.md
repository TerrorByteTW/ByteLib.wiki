# Using ByteLib's SQLite API
ByteLib comes with an extremely opinionated yet extensible SQLite wrapper, abstracting away so much boilerplate it'd make your head spin! ByteLib was designed to look and feel like an ORM without taking away the power of raw SQL. 

To get started, in your plugin's wiring class, add `SqliteModule()` to your `modules()` function. Below is an example from DimensionPause:
```java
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
                    new DimensionPauseModule(),
                    new SqliteModule("dimensionpause.db")
            );
        }
    }
}
```