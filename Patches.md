Patches are loaded in alphabetical order from `.os/patches/*.lua`
Patches have access to addEnvPatch and addProgramMeta as part of their environment.

`addEnvPatch(fn)`
where `fn` is a function taking 3 arguments.
1. Freshly spawned Program's environment.
2. Spawned Program's internal metadata table.
3. Arguments table the Program was spawned with. (can be modified)

`fn` will be called when a new program is spawned via `os.spawn`, `shell.openTab`, or `multishell.launch`

`addProgramMeta(fn)`
where `fn` is a function taking 3 arguments.
1. Program metadata table that will be returned to the caller.
2. Program's internal metadata table
3. Caller's internal metadata table

`fn` will be called to generate the returned table for a living program when calling `os.getProgram(pid)` or `os.getPrograms()`

A single patch file may register multiple EnvPatches or ProgramMeta functions

EnvPatches and ProgramMeta functions are run in order of their registration