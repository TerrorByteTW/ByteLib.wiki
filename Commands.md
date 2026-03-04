# Commands API
This API is currently very poorly designed as I'm still improving it. Currently, you must create a class which implements `CommandRegistration` from ByteLib. This class requires implementing the `register()` method, which is called during Plugin Bootstrap. Registering your Brigadier commands is done here. From this point on, it's up to you to handle this process.

Internally, ByteLib utilizes its own `PluginLifecycle` API surface and creates a lifecycle class called `CommandsLifecycle` which registers each command during `onEnable()`. 

# Commands API

ByteLib's Commands API is a DSL for Brigadier that makes command authoring easier while still providing all the amazing features Brigadier offers over the legacy `CommandExecutor` API in Spigot.

### Key capabilities
- Fluent Brigadier DSL (`literal`, `argument`, `then`, `requires`, `executes`, `suggests`)
- DI-backed command callbacks
- Complex permission logic (`allOf`, `anyOf`, `not`)
- Static and dynamic suggestions
- Dynamic generation of subcommands/subarguments at registration time

---

## Quick start

```java
package org.reprogle.bytelib.commands.examples;

import com.google.inject.Inject;
import com.mojang.brigadier.arguments.StringArgumentType;
import io.papermc.paper.command.brigadier.Commands;
import io.papermc.paper.command.brigadier.argument.ArgumentTypes;
import net.kyori.adventure.text.minimessage.MiniMessage;
import org.reprogle.bytelib.commands.CommandFactory;
import org.reprogle.bytelib.commands.CommandRegistration;
import org.reprogle.bytelib.commands.dsl.*;

import java.util.List;

public final class ExampleGuildCommandRegistration implements CommandRegistration {
    private static final MiniMessage MM = MiniMessage.miniMessage();

    private final CommandFactory factory;

    @Inject
    public ExampleGuildCommandRegistration(CommandFactory factory) {
        this.factory = factory;
    }

    @Override
    public void register(Commands commands) {
        LiteralNode root = CommandDsl.literal("guild")
                .requires(PermissionChecks.permission("bytelib.guild.use"))
                .then(CommandDsl.literal("invite")
                        .requires(PermissionChecks.playerOnly())
                        .then(CommandDsl.argument("player", ArgumentTypes.player())
                                .executes(GuildInviteCallback.class, factory)))
                .then(CommandDsl.literal("setrank")
                        .requires(PermissionChecks.allOf(
                                PermissionChecks.playerOnly(),
                                PermissionChecks.permission("bytelib.guild.admin")
                        ))
                        .then(CommandDsl.argument("rank", StringArgumentType.word())
                                .suggests(Suggest.fixedWithTooltip(List.of(
                                        Suggest.suggestion("member", MM.deserialize("<gray>Default guild member</gray>")),
                                        Suggest.suggestion("officer", MM.deserialize("<yellow>Can manage invites</yellow>")),
                                        Suggest.suggestion("leader", MM.deserialize("<red>Full guild control</red>"))
                                )))
                                .executes(ctx -> 1)));

        commands.register(root.build().build());
    }
}
```

---

## Execution styles

### Inline lambda
Inline lambda's provide the ExecutionContext for a command, but do not provide any other functionality. Use this for simple commands that don't require any complex logic.

```java
.executes(ctx -> {
    return 1;
})
```

### DI callback class
If your command requires complex logic, you can break that out into a `CommandCallback` class
```java
.executes(MyCallback.class, factory)
```

Instead of passing a Lambda, pass two arguments: The first is a class which implements `CommandCallback` and can use `@Inject` dependencies. The second is a `CommandFactory`, which you can obtain simply by injecting `CommandFactory` in your `CommandRegistration` class's constructor.

The Commands API will instruct Guice to build the Callback class and execute it once built.

---

## Suggestions

### Multiple suggestions in one call
```java
.suggests(Suggest.fixed("member", "officer", "leader"))
```

### With tooltips (Adventure Components)
```java
.suggests(Suggest.fixedWithTooltip(List.of(
    Suggest.suggestion("member", MM.deserialize("<gray>Default guild member</gray>")),
    Suggest.suggestion("officer", MM.deserialize("<yellow>Can manage invites</yellow>"))
)))
```

### Programmatic suggestions
```java
.suggests(Suggest.dynamic((ctx, remaining) ->
    rankService.getRanks().stream()
        .filter(rank -> rank.startsWith(remaining))
        .map(Suggest::suggestion)
        .toList()
))
```

### Programmatic suggestions with tooltips
```java
.suggests(Suggest.dynamic((ctx, remaining) ->
    rankService.getRanks().stream()
        .filter(rank -> rank.startsWith(remaining))
        .map(rank -> Suggest.suggestion(
            rank,
            MM.deserialize("<gray>Rank:</gray> <yellow>" + rank + "</yellow>")
        ))
        .toList()
))
```

---

## Dynamic subarguments (programmatic tree generation)

You can dynamically generate subarguments/subcommands during registration.

```java
import com.mojang.brigadier.arguments.StringArgumentType;
import org.reprogle.bytelib.commands.dsl.CommandDsl;
import org.reprogle.bytelib.commands.dsl.LiteralNode;
import org.reprogle.bytelib.commands.dsl.Suggest;

import java.util.List;

LiteralNode root = CommandDsl.literal("module");

List<String> modules = List.of("chat", "guilds", "economy");

for (String module : modules) {
    root.then(
        CommandDsl.literal(module)
            .then(CommandDsl.argument("state", StringArgumentType.word())
                .suggests(Suggest.fixed("enable", "disable"))
                .executes(ctx -> {
                    String state = ctx.getArgument("state", String.class);
                    // Handle: /module <module> <state>
                    return 1;
                }))
    );
}
```

This generates branches like:
- `/module chat <state>`
- `/module guilds <state>`
- `/module economy <state>`

---

## Permission checks

Use `PermissionChecks`:

- `permission("node")`
- `playerOnly()`
- `consoleOnly()`
- `senderType(...)`
- `allOf(...)`
- `anyOf(...)`
- `not(...)`

Example:
```java
.requires(PermissionChecks.allOf(
    PermissionChecks.playerOnly(),
    PermissionChecks.permission("bytelib.guild.admin")
))
```

---

## `DslCommandRegistration`: what it is and when to use it

`DslCommandRegistration` is an **optional adapter** that wraps a prebuilt `LiteralNode` and exposes it as a `CommandRegistration`.

### Why you might want it
Use it when you want to:

- Build command trees in separate providers/builders
- Reuse command roots across modules/tests
- Keep registration classes thin (or avoid writing one per command)
- Standardize registration of prebuilt DSL roots

### Why you might skip it
If you prefer explicit classes like `ExampleGuildCommandRegistration` for each top-level command, you don’t need this adapter.

### Example usage

```java
package org.reprogle.bytelib.commands.examples;

import com.google.inject.Inject;
import io.papermc.paper.command.brigadier.argument.ArgumentTypes;
import org.reprogle.bytelib.commands.CommandFactory;
import org.reprogle.bytelib.commands.CommandRegistration;
import org.reprogle.bytelib.commands.dsl.CommandDsl;
import org.reprogle.bytelib.commands.dsl.DslCommandRegistration;
import org.reprogle.bytelib.commands.dsl.LiteralNode;
import org.reprogle.bytelib.commands.dsl.PermissionChecks;

public final class GuildRegistrationFactory {
    private final CommandFactory factory;

    @Inject
    public GuildRegistrationFactory(CommandFactory factory) {
        this.factory = factory;
    }

    public CommandRegistration create() {
        LiteralNode root = CommandDsl.literal("guild")
            .requires(PermissionChecks.permission("bytelib.guild.use"))
            .then(CommandDsl.literal("invite")
                .then(CommandDsl.argument("player", ArgumentTypes.player())
                    .executes(GuildInviteCallback.class, factory)));

        return new DslCommandRegistration(root);
    }
}
```

Then add the returned `CommandRegistration` to your DI registration set (pattern depends on your module design).

---

## Important registration note (Paper Brigadier)

Use:

```java
commands.register(root.build().build());
```

The literal command node defines the command identity.  
No separate label argument is needed in this registration flow.

---

## Lifecycle + DI clarification

- `CommandRegistration` implementations are discovered at startup via DI multibinding (`Set<CommandRegistration>`)
- Callback classes are **not** discovered that way; they are instantiated on command execution via `CommandFactory` (`GuiceCommandFactory`)

---

## Troubleshooting

### Command not showing
- Ensure your class is bound into `Set<CommandRegistration>`
- Ensure `CommandsModule` is installed

### Callback DI failing
- Ensure callback dependencies are bound
- Ensure callback implements `CommandCallback`

### Suggestions not appearing
- Ensure the argument node is reachable
- Ensure provider returns values for current `remaining`

### Permission always denied
- Verify exact permission strings
- Validate sender context assumptions

---

## Recommended conventions

- One `CommandRegistration` per top-level command (or use `DslCommandRegistration` adapter if preferred)
- Use DI callback classes for non-trivial logic
- Use inline lambdas for very small handlers
- Keep permission nodes in constants
- Add tests for parse paths, suggestions, and permission gates