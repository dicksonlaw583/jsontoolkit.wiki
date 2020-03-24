# Function Listings

## Extended Operations

- `json_exists(jsonstruct, <path>)`: Returns 1 if the path exists, or the NEGATIVE of the depth at which the path stops existing if the path does not exist.
- `json_get(jsonstruct, <path>)`: Return the value at the given path, or undefined if it does not exist. See: [Example](Paths#simple-access)
- `json_set(@jsonstruct, <path>, value)`: Sets the value at the given path. **The value to set to must not be a JSON structure** --- if it is, please use `json_set_nested()` instead. Returns 1 if successful, or the NEGATIVE of the depth at which the path fails if unsuccessful. See: [Example](Paths#simple-access)
- `json_insert(@jsonstruct, <path>, value)`: Inserts the value at the given path, shifting back values instead of replacing if the path ends at a list. If the path ends with `undefined`, this implies that the path ends at a list, and appends the value to the end of that list. It is otherwise identical to json_set() if the path ends at a map. **The value to insert must not be a JSON structure** --- if it is, please use `json_insert_nested()` instead. be Returns 1 if successful, or the NEGATIVE of the depth at which the path fails if unsuccessful.
- `json_unset(@jsonstruct, <path>)`: Removes the entry at the given path. If the path ends at a map, it removes that key-value pair. If the path ends at a list, it removes that entry and shifts all entries after it back. Returns 1 if successful, or the NEGATIVE of the depth at which the path fails if unsuccessful.
- `json_clone(jsonstruct)`: Return a deep clone of the given JSON data.
- `json_set_nested(@jsonstruct, <path>, jsonsubstruct)`: Sets the given JSON sub-structure as a nested structure in the given JSON data at the given path. Returns 1 if successful, or the NEGATIVE of the depth at which the path fails if unsuccessful.
- `json_insert_nested(@jsonstruct, <path>, jsonsubstruct)`: Inserts the given JSON sub-structure as a nested structure in the given JSON data at the given path, shifting back values instead of replacing if the path ends at a list. If the path ends with `undefined`, this implies that the path ends at a list, and appends the value to the end of that list. It is otherwise identical to json_set_nested() if the path ends at a map. Returns 1 if successful, or the NEGATIVE of the depth at which the path fails if unsuccessful. See: [Example](Paths#ending-a-path-with-undefined-for-json_insert-or-json_insert_nested)
- `json_destroy(@jsonstruct)`: Destroys the given JSON structure.

## Loading and Saving

- `json_load(fname)`: Load the given file name, decode it and return a JSON structure.
- `json_save(fname, jsonstruct)`: Encode the given JSON structure and save it in the given file name.
- `json_load_encrypted(fname, key)`: Load the given file name, decrypt with the given key and decode it, then return a JSON structure.
- `json_save_encrypted(fname, jsonstruct, key)`: Encode the given JSON structure and encrypt the result with the given key, then save it in the given file name.

## Encoding and Decoding

- `json_encode_as_list(jsonstruct)`: Same as `json_encode()`, but strips the `{"default":` and `}` around the top-level list.
- `json_encrypt(jsonstruct, key)`: Encode to JSON using `json_encode()`, then encrypt the result using the given key and return the resulting string.
- `json_decrypt(jsonencstr, key)`: Decode the encrypted JSON string using the given key, then decode the result using `json_decode()` and return the final JSON structure.

## JSON Constructors

- `JsonStruct(toplevel_or_fname)`: Denotes a JSON data structure, headed by the given top structure (should be `JsonMap(...)` or `JsonList(...)`. This represents an actual data structure ID and should be the final value stored in variables. If the top-level structure is `JsonMap(...)`, a map will be returned. If the top-level structure is `JsonList(...)`, a map with a `"default"` key containing the list will be returned, as per `json_decode()` convention.

**Alternative usage**: If a file name string is provided to `JsonStruct()`, this is the same as `json_load()`.

- `JsonList(...)`: Denotes a JSON array with the given key-value pairs. Use this only within `JsonStruct(...)`, `JsonList(...)` or `JsonMap(...)`.

- `JsonMap(...)`: Denotes a JSON object with the given key-value pairs. Use this only within `JsonStruct(...)`, `JsonList(...)` or `JsonMap(...)`.

### Examples of Constructor Usage

```
hiscore_data = JsonStruct(JsonMap(
    "last_updated", "2017-09-07 14:14:14",
    "data", JsonList(
        992, 581, 317, 226, 102
    )
));
```
```
player = JsonStruct(JsonMap(
    "name", "Alice Anderson",
    "age", 32
));
```

## Iteration Aids

JSON toolkit allows you to iterate through a JSON structure or a sublayer of it using the following syntax:
```
for (var iter = json_iterate(jsonstruct, <path>, ds_type_<map or list>); json_has_next(iter); json_next(iter))
```
Inside the loop, you may refer to the current value as `iter[JSONITER.VALUE]` (`iter[0]`) and the current key or index as `iter[JSONITER.KEY]` (`iter[1]`).

### Example of Iteration Usage
```
var json_data = JsonStruct(JsonMap(
    "Alice", JsonMap(
        "age", 23,
        "likes", JsonList("archery", "arts", "aikido")
    ),
    "Bob", JsonMap(
        "age", 26,
        "likes", JsonList("basketball", "backgammon", "bulgogi")
    )
));
for (var i = json_iterate(json_data, ds_type_map); json_has_next(i); json_next(i)) {
    var name = i[JSONITER.KEY],
        message = "Hello from " + name + "! " + name + " likes ";
    for (var j = json_iterate(json_data, name, "likes", ds_type_list); json_has_next(j); json_next(j)) {
        if (j[JSONITER.KEY] > 0) {
            message += " and ";
        }
        message += j[JSONITER.VALUE];
    }
    message += ".";
    show_message(message);
}
```