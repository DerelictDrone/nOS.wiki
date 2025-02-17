Modifies the environment's fs lib to allow support for virtual / custom file handlers.

Internal Program Metadata:

`local_mounts`: Filesystem object for program's mounts. Indexes the global_mounts table as a backup but can never write new files or directories to it.

Provides:

`fs.getLocalMounts()` a function returning 1 value

Returns:

1. The Program's virtual filesystem table, has a custom index and newindex method allowing access using directory/file paths

`fs.setPreferVirtualFiles(bPreferVirtualFiles)` a function taking 1 arg

1. Boolean value

When true, fs methods will target virtual files and directories first over real files

Defaults to true

`fs.getPreferVirtualFiles()` a function returning 1 value

Returns:

1. Boolean value, what getPreferVirtualFiles currently is

`fs.mount(dir,data)` a function taking two args

1. Path to create virtual files for
2. Table containing files, a key indexed table where keys are the file names

Keys may point to strings or tables where [1] is the data and [2] is a handle generating function taking `(self,mode)` where mode is a string like mode in `fs.open(path,mode)`

`fs.mountLocal(dir,data)` alias of `fs.mount`

`fs.mountGlobal(dir,data)` same as `fs.mount` but places filesystem in global table, allowing other programs to access it.

`fs.isVirtual(name)` a function taking one arg and returning one value

1. Path to file or directory to check if virtual
Returns:
1. Bool representing if path exists and is virtual or not

`isVirtual` will respect `preferVirtualFiles` and return `virtualFile` first if on, or only check virtual if a real file/directory does not exist at `name`

`fs.flushVirtualToDisk(vname,[rname])` a function taking one arg and one optional arg and returning two values

1. Path to virtual file to flush
2. Optional, if present will output contents of virtual file to this filename, otherwise uses same path and name as vname

Returns:
1. Whether or not operation was successful
2. Error message for why operation didn't succeed

Includes changes to other fs functions not mentioned here.