Modifies the environment's fs lib to add the option for path transforming functions

Includes one default path transformation, making all file paths in fs relative to a current working directory(cwd)

Provides:

`fs.setAllPathsAbsolute(bAbsolute)` a function taking one arg

1. Whether or not all fs paths should be absolute(relative to root)

Defaults to false

`fs.getAllPathsAbsolute()` a function returning one value

Returns:
1. Boolean whether or not all fs paths will be absolute(relative to root)

`fs.setCWD(sCWD)` a function taking one arg

1. A string to set the CWD to

Defaults to false

`fs.getCWD()` a function returning one value

Returns:
1. A string representing the current working directory

`fs.addPathTransform(fn)` a function taking 1 arg and returning 1 value

1. A function taking 1 arg, a string of the path, and returning 1 arg, the modified/original path

Returns:

1. The index that the function was placed at in the `path_transform` table

`fs.removePathTransform(fn)` a function taking 1 arg and returning 1 value

1. A function already in the `path_transforms` table OR a numeric index to the `path_transforms` table

Returns:

1. Whether or not a function was successfully removed