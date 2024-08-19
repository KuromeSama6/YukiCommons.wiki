YukiCommons provides a simple and straightforward way to handle commands once and for all, on any of your servers, be it Spigot or your proxy server. In the backend, YukiCommons uses [JCommander](https://github.com/cbeust/jcommander) as its command processor to have Linux-like command syntax.

## Registering Commands
To register your command handlers to YukiCommons, you'll need to put all the commands in a package (for example, put all your plugin's command handlers under the `command` package in your plugin). Then, call `IYukiCommonsAPI#RegisterCommands(IAbstractPlugin plugin, String package)` with that package's full path (for example, `com.mydomain.myplugin.command`). YukiCommons will scan for all command handlers under that package (recursive). For instance,

```java
public class MyPlugin extends JavaPlugin implements IAbstractPlugin {
    @Getter
    private static MyPlugin instance;
    // ... IAbstractPluginImplementations
    // ... Other plugin logic
}
```
```java
IYukiCommonsAPI.Get().RegisterCommands(MyPlugin.getInstance(), "com.mydomain.myplugin.command");
```