Modifies the environment's fs lib with helper functions

Provides:

`fs.splitPath(path)` a function taking 1 arg and returning 1 value.
1. String of the path to split up

Returns:
1. Table containing each element in the directory.

Example:
```
fs.splitPath("dir/test1/test2/")
```
Returned value
```
{"dir","test1","test2",""}
```