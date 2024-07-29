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