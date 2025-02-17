Replaces the 3 stdio pipes with custom pipe objects.

Program Metadata provided:

`pipes`: Table with the opposite sides of stdout,stdin,stderr in a numbered array.

Readable pipes returned via the pipes table will not be readable but allow forking via `pipe._handle.fork()` to get a new Readable pipe.

Internal Program Metadata:

`pipes`: Table containing the internal pipes of the program, numerically ordered same as pipes_ext

`pipes_ext`: Table copied for returning `pipes` for Program Metadata

`pipe_meta`: Metatable for pipes within the context of this program (for typematching with io's libraries)

Provides:

`io.createPipePair()` a function returning two values

Returns:

1. Readable Pipe
2. Writable Pipe

The two pipes returned are linked.

`GenericPipe._handle.fork()` a function returning one value.

Returns:

1. A new pipe copied from this one.

Forked readable pipes will contain data on next write, every fork gets its own internal buffer.

`ReadablePipe._handle.peek(ind)` a function taking one arg and returning one value

1. Index from start to retrieve value from without shifting table

Returns:

1. Value at readable buffer index(any)

`ReadablePipe._handle.seek(n)` a function taking one arg

1. Removes n values from the buffer without returning them

`ReadablePipe._handle.length()` a function returning one value

Returns:

1. Number of values in buffer(characters, numbers, etc) (value is cached)