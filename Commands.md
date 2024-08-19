YukiCommons provides a simple and straightforward way to handle commands once and for all, on any of your servers, be it Spigot or your proxy server. In the backend, YukiCommons uses [JCommander](https://github.com/cbeust/jcommander) as its command processor to have Linux-like command syntax.

## Registering Commands
To register your command handlers to YukiCommons, you'll need to put all the commands in a package (for example, put all your plugin's command handlers under the `command` package in your plugin). Then, call `IYukiCommonsAPI#RegisterCommands(IAbstractPlugin plugin, String package)` with that package's full path (for example, `com.mydomain.myplugin.command`). YukiCommons will scan for all command handlers under that package (recursive). For instance,

```java
public class MyPlugin extends JavaPlugin implements IAbstractPlugin {
    @Getter
    private static MyPlugin instance;
    // ... IAbstractPlugin Implementations
    // ... Other plugin logic
}
```
```java
IYukiCommonsAPI.Get().RegisterCommands(MyPlugin.getInstance(), "com.mydomain.myplugin.command");
```

## Writing a Command Handler
Before starting, make sure that you've declared that command to your plugin's `plugin.yml`'s `commands` section, otherwise the command may not be recognized when executed in-game.

Then, create a new class and have it implement `ICommandHandler<T>`, where `T` is the type of your command parameter. See JCommander's documentations for how parameter objects work. Make sure that your parameter object class has a default (no args) constructor. It is advised that you define your parameter object class as a nested class within your command handler.

Add the `@CommandHandler` annotation to your command handler class in order for YukiCommons to pick it up during the command registration process.

### Example
```java
package host.misaki.misakiffa.command;

import com.beust.jcommander.Parameter;
import host.misaki.misakiffa.MisakiFFA;
import host.misaki.misakiffa.game.Arena;
import moe.protasis.yukicommons.api.command.CommandHandler;
import moe.protasis.yukicommons.api.command.IAbstractCommandExecutor;
import moe.protasis.yukicommons.api.command.ICommandHandler;
import moe.protasis.yukicommons.api.exception.command.CommandExecutionException;
import moe.protasis.yukicommons.api.exception.command.InvalidCommandException;
import moe.protasis.yukicommons.api.exception.command.PermissionDeniedException;
import moe.protasis.yukicommons.json.JsonWrapper;
import moe.protasis.yukicommons.util.JsonUtil;

import java.io.File;

@CommandHandler
public class ArenaAdminCommand implements ICommandHandler<ArenaAdminCommand.Params> {
    @Override
    public void HandleInternal(IAbstractCommandExecutor executor, Params args) {
        if (args.doReload) {
            MisakiFFA.getInstance().ReloadArenaAndKits();
            executor.SendMessage(String.format("Reloaded, %d total", Arena.getPool().size()));
            return;
        }

        if (args.doSetSpawn != null) {
            if (!executor.IsPlayer()) throw new PermissionDeniedException();

            String id = args.doSetSpawn;
            Arena arena = Arena.getPool().get(id);

            if (arena == null) throw new InvalidCommandException(String.format("No such arena: %s", id));
            if (arena.getFileLocation() == null) throw new CommandExecutionException(String.format("No file location specified for arena %s", id));

            arena.getCfg().Set("spawn", executor.GetPlayer().GetBukkitPlayer().getLocation());
            arena.getCfg().Save(arena.getFileLocation());
            return;
        }

        if (args.doCreateArena != null) {
            String id = args.doCreateArena;
            File file = new File(MisakiFFA.getInstance().getDataFolder() + String.format("/arena/%s.json", id));
            JsonWrapper json = JsonUtil.UpdateAndWrite(file, MisakiFFA.getInstance().getResource("arena.json"));

            new Arena(json, file);
            executor.SendMessage(String.format("Arena created: %s", id));
            return;
        }

    }

    @Override
    public String GetName() {
        return "aarena";
    }

    @Override
    public String[] GetAliases() {
        return new String[0];
    }

    public static class Params {
        @Parameter(
                names = {"-s", "--spawn"},
                description = "Sets the spawn location to the executor's current location for the specified arena."
        )
        private String doSetSpawn;

        @Parameter(
                names = {"-c", "--create"},
                description = "Creates an arena by that name."
        )
        private String doCreateArena;

        @Parameter(
                names = "-r",
                description = "Reloads all arena data."
        )
        private boolean doReload;
    }
}
```
An example from one of the plugins I develop, a FFA (Free-for-All) PVP plugin.

### Explanation
- `String GetName()`: The name, or label of this command. This is the command's "official" name.
- `String[] GetAliases()`: Any aliases of this command. Should not include what is returned by `GetName()`. If this command has no other aliases, return an empty array.
- `Params`: This nested class is the parameter object for this command handler. This parameter object should confront to JCommander's syntax and logic in creating parameter objects.

### Handling the Command
Logic for handling the command is to be implemented in `HandleInternal(IAbstractCommandExecutor executor, T args)` in which `executor` is an abstract executor representing the executor of this command (may be the console, on Spigot and proxy), and `args` is the parameter object processed by JCommander, of the type that you specified in `ICommandHandler<T>`.

### Exceptions in Handling
YukiCommons provides supports for exceptions in the command handling process.
