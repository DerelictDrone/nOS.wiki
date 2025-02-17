Modifies the environment's fs lib allowing for symbolic links to files.

To make a symbolic link, make a file named `filename.ext` and append `.sym` to it

Inside of sym write the new path you'd like it to direct to

For example
`startup.lua.sym`
containing
```
nos_startup.lua
```
Any program targeting startup.lua will now direct to nos_startup.lua

Directories can also be symbolically linked, as long as they contain a path to a directory the link will be treated as a directory.

Provides:

`fs.getSymRef(filename)` a function taking one arg and returning one value
1. File path

Returns:
1. File path after checking all directories or files for symbolic links

Not necessary unless you turn off bPreferSymbols

`fs.getSymRefLiteral(filename)`

`fs.setPreferSymbols(bPreferSymbols)` a function taking one arg
1. Set whether or not fs operations will return symbolic links to files over original files

`fs.getPreferSymbols()` a function returning one arg

Returns:
1. Whether or not fs will prefer symbolic links over original files

Note:
Symbolic link files are hidden from list / find