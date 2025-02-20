Internally, nOS tracks Programs as tables containing any data associated with managing them.

Program tables can be accessed by Patches upon their creation via `os.spawn`.

***

By default, Program tables contain the following:

* `pid`: The pid of the program
* `name`: The filename of the program
* `env`: The environment of the program, modifying this will affect non-local variables for the program
* `startTime`: The value from `os.clock()` (the uptime of the computer) at spawn
* `listeners`: A Numeric Indexed Table of event names this program is listening for. Starts populated with `"NOS_no_filter"`
* `onExit`: A Numeric Indexed Table of functions taking this `Program` to call upon cleanup from death.
* `coroutine`: Not available during `patchEnv`, the raw coroutine of this program.

Program tables may also contain as part of nOS:
* `dead`: Boolean, signifying this program has died and will be cleaned up next event run.

Patches and modules may store their own information in this table safely.

***

Public Program tables are created by `os.getProgram(pid)` by copying values from the Program Table using functions provided by Patches or Modules with `addProgramMeta(fn)`, to a new table and returning it.

nOS provides these default values:
* `pid`
* `name`
* `startTime`

When outputting tables, try to copy them instead of just passing them directly, to avoid propagation of any modifications.