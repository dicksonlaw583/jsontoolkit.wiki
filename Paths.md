Many JSON Toolkit functions rely on the concept of **paths**. This is the sequence of indices to access in order, starting from the root, when targeting a specific value in the JSON nested structure.

## Example
```
{
  "characters": [
    {
      "name": "Alice",
      "hp": 23,
    },
    {
      "name": "Bob",
      "hp": 34
    },
    {
      "name": "Caitlyn",
      "hp": 45
    }
  ]
}
```

### Simple Access
In order to get at `"Caitlyn"`, the indices being accessed are (starting from the root level):

- `"characters"` in the root-level map
- `2` in the list nested under `"characters"` (third entry)
- `"name"` in the map nested under the list

Hence the path to `"Caitlyn"` is `"characters", 2, "name"`. Here are two examples of using this result (assuming that the data has been decoded to `json_data`):

```
// Get "Caitlyn"
name = json_get(json_data, "characters", 2, "name");
```

```
// Set "Caitlyn" to "Celina"
json_set(json_data, "characters", 2, "name", "Celina");
```

### Ending a path with `undefined` for `json_insert()` or `json_insert_nested()`

For `json_insert()` or `json_insert_nested()` **only**, you can end the path with `undefined` to imply that the target is a list, and indicate that you wish to append a value to it at the end. Using the same example as above, this adds a new nested entry to the list of characters (again assuming that the data has been decoded to `json_data`):

```
json_insert_nested(json_data, "characters", undefined, JsonStruct(JsonMap(
  "name", "David",
  "hp", 56
)));
```

The path used here is `"characters", undefined`.