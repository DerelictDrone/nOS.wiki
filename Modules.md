Modules are loaded after Patches.
Unlike Patches, Modules are designed to run in the background as separate Processes.

Modules have access to nOSModule as part of their environment.

nOSModule contains:
* blacklistEvent(event)
* whitelistEvent(event)
* addEnvPatch(fn)
* addProgramMeta(fn)
* getRawPrograms()

`blacklistEvent(event)` is a function taking 1 arg.
1. A string of the event name to filter.

When an event is blacklisted, nOS will emit the event name with `NOS_LL_` prepended to it.
To allow a blacklisted event to be emitted, queue event `NOS_PASS` with the event name and args

`whitelistEvent(event)` is a function taking 1 arg.
1. A string of the event name to remove from the event filter.

`addEnvPatch(fn)` is a function taking 1 arg.
1. See Patches

`addProgramMeta(fn)` is a function taking 1 arg.
1. See Patches

`getRawPrograms()` is a function taking no args, and returning 2 values.
1. Table of all living programs in the order they will run.
2. Table of all living programs, indexed by their PID

Both tables are passed by reference, modification isn't recommended.