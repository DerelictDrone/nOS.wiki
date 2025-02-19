Loads a fresh copy of /rom/apis files, in the same way CraftOS does, using the environment of the program.

This disallows modification to fs and other such apis from propagating to other spawned programs.

Provides:

`_G.createProxyTable(tables,deny_access)` a function taking two args and returning one value

1. Numeric Indexed Table of tables to add to this proxy, access order is determined by the order in this table.
2. Whether or not this proxy should be accessible by `getmetatable()`, if true attempting to access this metatable will return `false` (`debug.getmetatable()` still works)