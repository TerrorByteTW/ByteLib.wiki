# Commands API

> [!WARNING]
> This is an **extremely dense** wiki page, and some information may be inaccurate. If you find inaccuracies, please report them by opening an issue!

ByteLib's Commands API is a DSL for Brigadier that makes command authoring easier while still providing all the amazing features Brigadier offers over the legacy `CommandExecutor` API in Spigot.

### Key capabilities
- Fluent Brigadier DSL (`literal`, `argument`, `then`, `requires`, `executes`, `suggests`)
- DI-backed command callbacks
- Complex permission logic (`allOf`, `anyOf`, `not`)
- Static and dynamic suggestions
- Dynamic generation of subcommands/subarguments at registration time

---

## Brigadier vs Commands API

You may be asking yourself: "Why would I use ByteLib's Commands API instead of Brigadier, when they're so similar?" Read the blurb below to understand the benefits, or skip down to the Quick Start section to just get started.

<details>
<summary>Comparison</summary>
The benefit to Commands API is that it provides helpers to reduce boilerplate code that Brigadier typically requires, and also provides first class support for Google Guice out of the box. Here's an example of two identical commands, one written with Brigadier and one written with the Commands API:

```java
/**
 * Plain Paper Brigadier example:
 * /rank set <player> <rank>
 */
public final class BrigadierCommand {
    private BrigadierCommand() {}

    public static void register(Commands commands) {
        LiteralArgumentBuilder<CommandSourceStack> root =
                LiteralArgumentBuilder.<CommandSourceStack>literal("rank")
                        .requires(src -> src.getSender().hasPermission("rank.use"))
                        .then(LiteralArgumentBuilder.<CommandSourceStack>literal("set")
                                .requires(src -> src.getSender().hasPermission("rank.set"))
                                .then(RequiredArgumentBuilder
                                        .<CommandSourceStack, String>argument("player", StringArgumentType.word())
                                        .then(RequiredArgumentBuilder
                                                .<CommandSourceStack, String>argument("rank", StringArgumentType.word())
                                                .suggests((ctx, builder) -> {
                                                    builder.suggest("member");
                                                    builder.suggest("officer");
                                                    builder.suggest("leader");
                                                    return builder.buildFuture();
                                                })
                                                .executes(ctx -> {
                                                    String player = ctx.getArgument("player", String.class);
                                                    String rank = ctx.getArgument("rank", String.class);

                                                    ctx.getSource().getSender()
                                                            .sendMessage("Set " + player + " to rank " + rank);
                                                    return 1;
                                                }))));

        commands.register(root.build());
    }
}
```

```java
/**
 * Commands API example:
 * /rank set <player> <rank>
 */
public final class CommandsAPICommandRegistration implements CommandRegistration {
    @Override
    public void register(Commands commands) {
        LiteralNode root = CommandDsl.literal("rank")
                .requires(PermissionChecks.permission("rank.use"))
                .then(CommandDsl.literal("set")
                        .requires(PermissionChecks.permission("rank.set"))
                        .then(CommandDsl.argument("player", StringArgumentType.word())
                                .then(CommandDsl.argument("rank", StringArgumentType.word())
                                        .suggests(Suggest.fixed("member", "officer", "leader"))
                                        .executes(ctx -> {
                                            String player = ctx.getArgument("player", String.class);
                                            String rank = ctx.getArgument("rank", String.class);

                                            ctx.getSource().getSender()
                                                    .sendMessage("Set " + player + " to rank " + rank);
                                            return 1;
                                        }))));

        commands.register(root.toCommandNode());
    }
}
```

They both look similar, but the Commands API command has slightly less boilerplate. This alone isn't enough to convince someone to use the Commands API over Brigadier, but once you start getting into `CommandCallback`s, complicated permission checks, variable arguments & suggestions, and dependency hell, the Commands API makes it trivially easy to expand your command(s).

</details>

---

## Quick Start

To register a command with the Commands API, create a class that implements the `CommandRegistration` interface, then override the `register(Commands command)` method with your Command registration.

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

        commands.register(root.toCommandNode());
    }
}
```

Read below to understand how the Commands API differs from Brigadier, how it's similar, and how to best utilize its benefits.

---

## Create a command

The Commands API utilizes ByteLib's own `PluginLifecycle` API surface internally. It creates a lifecycle class called `CommandsLifecycle` which registers each command during `onEnable()`. 

For the Commands API to find and register your Command, you must implement the `CommandRegistration` interface from ByteLib. Implementing that class requires you to override the `register(Commands commands)` method, which serves as your Command's registration entry point.

Use the `CommandDsl` class to create a command. `CommandDsl` is the main class that is used to create Commands API commands.

```java
// ...
public final class MyCommandRegistration implements CommandRegistration {
    @Override
    public void register(Commands commands) {
        LiteralNode root = CommandDsl.literal("myCommand");
        commands.register(root.toCommandNode());
    }
}
```

### Using Dependency Injection

The Commands API, like all other ByteLib API's, uses Google Guice to provide Dependency Injection. To inject dependencies into your command, you may create a constructor and annotate it with `@Inject` like normal

```java
// ...
public final class MyCommandRegistration implements CommandRegistration {
    private final MyService myService;
    private final CommandFactory factory;

    @Inject
    public MyCommandRegistration(MyService myService, CommandFactory factory) {
        this.myService = myService;
        this.factory = factory;
    }

    @Override
    public void register(Commands commands) {
        LiteralNode root = CommandDsl.literal("myCommand");
        commands.register(root.toCommandNode());
    }
}
```

`CommandFactory` is a special dependency provided by the Commands API which can be used to create complex command executors. You will read about it later.

---

## Permission checks

The Commands API's `requires()` method uses Predicates, just like Brigadier. However, unlike Brigadier, it also provides a set of prebuilt Predicates for Permission checks specifically. These Predicates allow for much more powerful permission checks without complicated `&&` and `||` chains.

> [!NOTE]
> The `PermissionChecks` Predicates do not support dynamic checks based on execution context. Therefore, you cannot check permissions based on things such as command arguments. The same applies to Brigadier. If you need dynamic permission checks, check permissions within the `executes()` handler

The following Predicates are included for you under the `PermissionChecks` class:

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

## Execution styles

The Commands API supports two ways of executing a command.

### Inline lambda
Inline lambda's provide the `CommandContext<CommandSourceStack>` for a command, but do not provide any other functionality. Use this for simple commands that don't require any complex logic.

```java
.executes(ctx -> {
    return 1;
})
```

### Callback class
For large and/or complex commands, putting the entire command in a single lambda may prove difficult. A version of the `executes()` method exists which takes a `CommandCallback` class and a factory, and executes the command that way.

```java
.executes(MyCallback.class, factory)
```

To use a Callback class, first create a constructor for your `CommandsRegistration` and inject `CommandFactory`, which you previously saw in the Quick Start section. 

Create a new class and ensure it implements `CommandCallback`. `CommandCallback` classes require an `execute(CommandContext<CommandSourceStack> context)` method. However, they are also able to inject dependencies in their constructor (Thanks to the `CommandFactory` you provided to the `LiteralNode`'s `executes()` method).

Below is an example of a `CommandCallback` class. This would be passed into the `executes()` method in your `CommandRegistration` implementation and executed from there:

```java
public class MyCommandCallback implements CommandCallback {

    private final BytePluginConfig config;

    @Inject
    public MyCommandCallback(BytePluginConfig config) {
        this.config = config;
    }

    @Override
    public int execute(CommandContext<CommandSourceStack> context) {
        String msg = config.config().getString("my-secret-message"); // Do something that uses a dependency
        context.getSource().getSender().sendPlainMessage("The secret message is: " + msg); // Send the msg to the command sender.
        return Command.SINGLE_SUCCESS; // Command.SINGLE_SUCCESS is equivalent to 1. You can also just do `return 1;`
    }

}

```

### Inherited executors

One special feature of ByteLib that Brigadier does not support is "inherited executors". For example, let's say you are making a command that has a bunch of optional arguments but you want the same handler to handle it. You'd have to define the same ".executes()" lambda on every single node of the tree. With ByteLib, the Commands API will automatically pass down the parent node's `.executes()` method to branches in the tree unless explicitly overridden. Take this snippet from the "Honeypot" plugin:

```java
.then(
    CommandDsl.literal("history")
        .requires(
            PermissionChecks.anyOf(
                PermissionChecks.permission("honeypot.history"),
                PermissionChecks.permission("honeypot.*"),
                PermissionChecks.isOp()
            )
        )
        .then(
            CommandDsl.argument("action", StringArgumentType.string())
                .suggests(
                    Suggest.fixedWithTooltip(List.of(
                            Suggest.suggestion("delete", Component.text("Delete history record for a player")),
                            Suggest.suggestion("query", Component.text("Query history for a player")),
                            Suggest.suggestion("purge", Component.text("Purges all history for all players"))
                        )
                    )
                )
                .then(
                    CommandDsl.argument("player", ArgumentTypes.player())
                        .suggests(
                            Suggest.dynamic(
                                (ctx, remaining) ->
                                    Bukkit.getOnlinePlayers()
                                        .stream()
                                        .filter(player -> player.getName().startsWith(remaining))
                                        .map(player -> Suggest.suggestion(player.getName()))
                                        .toList()
                            )
                        )
                        .then(
                            CommandDsl.argument("count", IntegerArgumentType.integer(1, 100000))
                        )
                )
                .executes(HoneypotHistory.class, factory))
)
```

Without inherited executors, you'd have to write this instead:

```java
.then(
    CommandDsl.literal("history")
        .requires(
            PermissionChecks.anyOf(
                PermissionChecks.permission("honeypot.history"),
                PermissionChecks.permission("honeypot.*"),
                PermissionChecks.isOp()
            )
        )
        .then(
            CommandDsl.argument("action", StringArgumentType.string())
                .suggests(
                    Suggest.fixedWithTooltip(List.of(
                            Suggest.suggestion("delete", Component.text("Delete history record for a player")),
                            Suggest.suggestion("query", Component.text("Query history for a player")),
                            Suggest.suggestion("purge", Component.text("Purges all history for all players"))
                        )
                    )
                )
                .executes(HoneypotHelp.class, factory)
                .then(
                    CommandDsl.argument("player", ArgumentTypes.player())
                        .suggests(
                            Suggest.dynamic(
                                (ctx, remaining) ->
                                    Bukkit.getOnlinePlayers()
                                        .stream()
                                        .filter(player -> player.getName().startsWith(remaining))
                                        .map(player -> Suggest.suggestion(player.getName()))
                                        .toList()
                            )
                        )
                        .executes(HoneypotHistory.class, factory)
                        .then(
                            CommandDsl.argument("count", IntegerArgumentType.integer(1, 100000))
                                .executes(HoneypotHistory.class, factory)
                        )
                )
                .executes(HoneypotHistory.class, factory))
        .executes(HoneypotHelp.class, factory)
)
```

Every single tree needs an execute branch in Brigadier. In ByteLib, the parent's executor is passed down unless it's overridden by an explicit call to `executes()`. This happens automatically and cannot be disabled.

---

## Arguments

Commands can be made extremely flexible via arguments. Brigadier (And by proxy, the Commands API) uses the concept of a "Command tree", where each "branch" is its own "command". In a sense, arguments are just nested commands.

To create an argument, chain your `LiteralNode` with `.then()` to create a new branch in the Command Tree, and then call `CommandDsl.argument()` inside it. The first argument is the argument name, and the second is the `ArgumentType`. 

```java
// Snippet
LiteralNode root = CommandDsl.literal("money")
                .requires(PermissionChecks.permission("money.balance.self"))
                .executes(ctx -> {
                    ctx.getSource().getSender().sendPlainMessage("You have $xxx!"); // Do whatever you need to return the balance
                })
                .then(CommandDsl.argument("player", ArgumentTypes.player())
                    .requires(PermissionChecks.permission("money.balance.other"))
                    .executes(ctx -> {
                        final PlayerSelectorArgumentResolver targetResolver = ctx.getArgument("player", PlayerSelectorArgumentResolver.class);
                        final Player target = targetResolver.resolve(ctx.getSource()).getFirst();
                        ctx.getSource().getSender().sendPlainMessage("Player " + target.getName() + " has $xxx!");
                    })
                );

```

You may also chain `.then()` with for loops. This generates branches like:
- `/module chat <state>`
- `/module guilds <state>`
- `/module economy <state>`

```java
// Snippet
LiteralNode root = CommandDsl.literal("module");

List<String> modules = List.of("chat", "guilds", "economy");

for (String module : modules) {
    root.then(
        CommandDsl.literal(module)
            .then(CommandDsl.argument("state", StringArgumentType.word())
                .executes(ctx -> {
                    String state = ctx.getArgument("state", String.class);
                    // Handle: /module <module> <state>
                    return 1;
                })));
}
```

> [!IMPORTANT]
> `.then()` normally takes `CommandDsl.argument()`, but can also take `CommandDsl.literal()`. It's important to understand the drawbacks of using `.literal()` in a `.then()` of a Command Tree. [See the Paper docs for more info](https://docs.papermc.io/paper/dev/command-api/basics/arguments-and-literals/).

`.then()` takes either a `LiteralNode` or an `ArgumentNode`, both of which are created by using `CommandDsl`. If you look carefully, the inside of `.then()` looks exactly like a regular command, and that's because it is! 

When a player runs "/money" in game and then presses the spacebar to go to the next argument, the game will allow them to enter a Player. You'll notice that the argument's value is stored in the `CommandContext<CommandSourceStack>`. Argument resolution and types are beyond the scope of this guide, [see Paper's documentation on Arguments and `ArgumentType`s](https://docs.papermc.io/paper/dev/command-api/arguments/minecraft/) for more information.

## Argument suggestions

You can suggest values for arguments to the player by using `suggests()`. These can be done explicitly or dynamically / programmatically. 

The most basic way to suggest values for an argument is to use `Suggest.fixed()`

```java
.suggests(Suggest.fixed("member", "officer", "leader"))
```

If you want to add tooltips to the suggestions (Text that displays when the player's mouse hovers over a suggested value), you can use `Suggest.fixedWithTooltip()`

```java
// Assuming `MM` is MiniMessage
.suggests(Suggest.fixedWithTooltip(List.of(
    Suggest.suggestion("member", MM.deserialize("<gray>Default guild member</gray>")),
    Suggest.suggestion("officer", MM.deserialize("<yellow>Can manage invites</yellow>"))
)))
```

Suggestions may also be made dynamically using `Suggest.dynamic()`. Use `Suggest.suggestion()` to actually create the suggestion.

```java
.suggests(Suggest.dynamic((ctx, remaining) ->
    rankService.getRanks().stream()
        .filter(rank -> rank.startsWith(remaining))
        .map(Suggest::suggestion)
        .toList()
))
```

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

Then add the returned `CommandRegistration` to your DI registration set (pattern depends on your module design). An example of doing this would be as follows:

```java
public final class YourPluginCommandsModule extends AbstractModule {
    @ProvidesIntoSet
    CommandRegistration provideGuildRegistration(CommandFactory factory) {
        LiteralNode root = CommandDsl.literal("guild")
            .then(CommandDsl.literal("setrank")
                .then(CommandDsl.argument("rank", StringArgumentType.word())
                    .executes(ctx -> 1)));

        return new DslCommandRegistration(root);
    }
}
```

To actually have that command be picked up by ByteLib when your plugin loads, you must add that module to your Wiring class (See the "Bootstrapping a Plugin" page for more info): 

```java
@Override
public List<Module> modules(PluginMeta meta, Path dataDir, ComponentLogger logger) {
    return List.of(
            new YourPluginModule(),
            new YourPluginCommandsModule()
    );
}
```

---

## Troubleshooting

### Command not showing
- Ensure your class implements `CommandRegistration`
- Ensure your Player meets the `requires()` criteria. In Brigadier, the command won't even show if the player or console cannot execute it, and attempting to run the command anyway will result in a "Command not found" message.

### Callback DI failing
- Ensure callback dependencies are bound
- Ensure callback implements `CommandCallback`

### Suggestions not appearing
- Ensure the argument node is reachable
- Ensure provider returns values for current `remaining`

### Permission always denied
- Verify exact permission strings
- Validate sender context assumptions