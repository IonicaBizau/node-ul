## Documentation

You can see below the API reference of this module.

### `merge(dst, src)` <sup><small><kbd>function</kbd></small></sup>

One-level merge. Faster than `deepMerge`.

#### Params
- **object** `dst`: The destination object.
- **object** `src`: The source object (usually defaults).

#### Return
- **object** The result object.

### `deepMerge()` <sup><small><kbd>function</kbd></small></sup>

Recursively merges the objects from the arguments, returning a new object.

Usage: `Ul.deepMerge(obj1, obj2, obj3, obj4, ..., objN)`

#### Return
- **object** The merged objects.

### `clone(item)` <sup><small><kbd>function</kbd></small></sup>

Creates a deep clone of the provided item.

#### Params
- **object | Array** `item`: The item that should be cloned

#### Return
- **object | Array** The cloned object

### `home()` <sup><small><kbd>function</kbd></small></sup>

Gets the home directory path on any platform. The value can also be accessed using `Ul.HOME_DIR`.

#### Return
- **string** The home directory path.

