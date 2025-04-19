A dpconfig method describes what value to modify and where to find it.
It takes input from a dpconfig widget, and then uses that to change a value somewhere in the datapack.

## Describing an accessor
An accessor describes how to change a value in a particular file. A method may have multiple accessors if it needs to change multiple different values in either one file or many.

An accessor is described by the following settings:

### `type`
The class of the final value to write to the JSON, i.e. the expected type of value.

Conversion will be attempted if input doesn't match. Runs after the `method` used to modify the value.

Can be `int` or `float`.

### `method`
Describes the way the value should be modified by the input.

Can be `multiply`, `add`, `subtract` or `set`. Anything else will overwrite the value with the input.

* `multiply` will multiply the original value by the input.
* `add` will add the input to the original value.
* `subtract` will subtract the input from the original value.
* `set` will overwrite the value with the input.

### `file_path`
Either a **single string** or a **list of strings** describing the file path(s).

**All** files whose paths **end** in the described `file_path` will match and be edited.

For example, `data/foo/bar/my_file.json` is acceptable as a file path.
It will match files whose paths look like this: `data/foo/bar/my_file.json` AND this: `overlay/data/foo/bar/my_file.json`.

If `overlay/data/foo/bar/my_file.json` is used as a file path, only this one file will match.

`my_file.json` is also acceptable, but it will match every file named this way, which is potentially risky.

`my_file` is not acceptable as a file path.

### `value_path`
The path to the key whose value we're trying to change in the JSON file, described with keys. The forward slash (`/`) is used as the dividing character.

For the sky color in a biome file it would look like this: `effects/sky_color`

If there's a list in the way, use an integer describing the index of the element. In a placed feature it might look like this: `placement/3/max_water_depth`
