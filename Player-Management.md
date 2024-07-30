YukiCommon's most extensive feature (yet) is the `WrappedPlayer` system, which provides abstraction for implementing player management logics.

# WrappedPlayer

A `WrappedPlayer` instance corresponds to a single player on a single server instance, be it Spigot or BungeeCord. Have your class implement the `WrappedPlayer` abstract both (same on both Spigot and Bungeecord).

To maintain abstraction in YukiCommons' design, and to provide compatibility for all kinds of server cores providing different APIs, the actual player object provided by the server core is wrapped in an `IAbstractPlayer` interface. Currently, YukiCommons provides support for players in the Bukkit API `org.bukkit.Player`, and players in the Bungeecord API `net.md_5.bungee.api.connection.ProxiedPlayer`. The corresponding `IAbstractPlayer` object can be acquired by calling `IAdapter.AdaptToPlayer`.