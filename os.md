API changes/additions broken up by source.

### nOS

Provides:
* `os.spawn(env,filename,...)` a function taking two args and a variable number of args and returning two values

1. Table to use for environment of program
2. Filename/path to program
3. Args to pass to program

Returns:

1. Pid of newly spawned program
2. Results of `os.getProgram(pid)` for this program

* `os.kill(pid)` a function taking one arg and returning one value

1. Pid of program to kill

Returns:
1. Boolean of whether or not program existed(and was killed)

* `os.exit()` a function taking no args

Marks self as dead and yields immediately.

* `os.getPid()` a function taking no args and returning one value

Returns:

1. Your own Pid

* `os.getPids()` a function taking no args and returning one value

Returns:

1. Numeric Indexed Table of all living program's Pids 

* `os.getProgram(pid)` a function taking one arg and returning one value

1. Pid of program to fetch

Returns:

1. Table containing public program information

* `os.getPrograms()` a function taking no args and returning one value

Returns:

1. Numeric Indexed Table of all programs, effectively the same as calling `os.getProgram(pid)` on all programs

* `os.getProgramStatus(pid)` a function taking one arg and returning one value

1. Pid of program to check status for

Returns:

1. Boolean of whether or not program exists.

Will currently return `true` even if program is dead and about to be cleaned up next execution tick.

Modifies:

* `os.pullEvent(...)`
Now takes multiple event strings at once
* `os.pullEventRaw(...)`
Now takes multiple event strings at once
* `os.version()`
Now returns `NOS 1.9`

### router_api.lua (patch)

Provides:

* os.makeRoute(modemside, [name]) a function taking one arg, and one optional arg, returns one value

* Modem side, or wrapped peripheral of modem
* Name for this connection, will default to client_ComputerID

Returns:

* Router object
