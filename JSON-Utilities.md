YukiCommons provides a handy utility class, `JsonWrapper`, to handle JSON in a null-safe fashion, similar to YamlConfiguration in the Bukkit API. `JsonWrapper` uses Google GSON as its JSON provider.

# JsonWrapper
## Instantiation

The `JsonWrapper` constructor supports instantiation from:
- No parameters - Creates an empty JsonWrapper instance.
- A `JsonObject` in `JsonElement` form.
- A `String` representing a block of JSON, parsed with the default GSON parser created using `new Gson();`.

## Getting Data
JsonWrapper uses a syntax to resolve paths to object in the JSON object similar to Bukkit's YamlConfiguraion. Each layer in the JSON object is seperated with a period(`.`). For example, to extract `baz` from the below JSON Object,

```json
{
  "foo": {
    "bar": {
      "apple": 1,
      "fruits": ["banana", "pineapple"],
      "baz": 888
    },
    "bar.child": 7
  }
}
```

simply use the path `foo.bar.baz`, as in
```java
jsonWrapper.GetInt("foo.bar.baz");
```

### Escaping a Period in a Path

To extract a value whose key contains a period, use backslash(`\`) to escape it, as in
```java
jsonWrapper.GetInt("foo.bar\.child");
```

### Get Methods
- `GetString`, `GetInt`, `GetBool`, `GetDouble`, `GetLong` - These do exactly what you think they do. Similar to YamlConfiguration in the Bukkit API, an optional `def` paramter allows the default value to be passed in, which will be returned if the requested path could not be resolved. If no default paramter is passed, a built-in default value is used (`0` for all numerical types, `false` for booleans, `null` for `String`s).
- `GetEnum<T>` - Gets an enum value, using `GetString` to resolve a String first, then parse it into an enum value using `Enum.valueOf`. A Enum class type is to be provided. A default value must be provided.
- `GetList<T>` - Gets a list backed by a `JsonArray`, in which all elements must be resolvable to `T`, using the default Gson `fromJson` method. Elements that cannot be converted will cause an error message to be printed and will be omitted from the final output, but will not stop method execution. If the initial path could not be resolved, returns an empty list. Not specifing a type will return the `JsonArray`, or `null` if the path could not be resolved.
- `GetObject<T>` - Gets a `JsonObject` based on the provided path, and then deserializes into an object of the specified type using the default Gson `fromJson` method. Returns `null` if the path could not be resolves, or the operation fails. Not specifing a type will return the `JsonObject` contained by a new instance of a `JsonWrapper`, or `null` if the path could not be resolved.

## Setting Data

Setting a value is simple - simply provide a path and the desired value. The below types are supported:
- Primitives and Strings
- Enums
- `JsonElement`s
- `Map`s and `List`s
- `IJsonSerializable`s
- Conditional support for `ItemStacks` (Available on Spigot only).

All other unsupported types are set via calling the object's `toString()` method.

## Presence of a Key

To see if a key is present, use the `Has(String path)` method.

# IJsonSerializable
`IJsonSerializable` is an interfaces that marks types serializable by JsonWrapper. This interface can also serve as a marker interface should there be no implementation of the default `Serialize` method.

# JsonUtil

JsonUtil provides a collection utility methods, such as reading and writing from/to JSON files.