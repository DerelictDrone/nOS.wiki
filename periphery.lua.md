A patch that splits peripherals into two libraries contained within one wrapping library.

`remotelib` and `locallib`
Behavior defaults to indexing `locallib` for backwards compatibility
To enable `remotelib` and the replacements that use both `remotelib` and `locallib` set `peripheral.localonly = false`

Functions specifying `remotelib` or `locallib` are also available in `peripheral` but are indexed with priority:
1. remotelib
2. hybridlib (base peripheral table)
3. locallib

Provides
`peripheral.remotelib.ping(host,[type])` a function taking one arg and one optional arg and returning one value

1. Hostname to ping for peripherals, use "*" for any host
2. Type of peripheral to scan for, switches ping to use `find` instead of `getNames`

Returns:

1. Table containing peripheral names

`peripheral.remotelib.createRemotePeripheral(host,name,meta)` a function taking three args

1. Hostname that peripheral was sourced from
2. Peripheral name
3. Table optionally containing `types` table and `methods` table

This populates the remote peripherals table with the created peripheral or merges new information into an existing entry (if types or methods were missing at creation will update them if they're present)

Methods is a numeric indexed table of strings
Types is a numeric indexed table of strings with each string also being a key-value pair set to `true`
Example:
```
{
 "type1",
 "type2",
 type1 = true,
 type2 = true
}
```

`peripheral.remotelib.removeRemotePeripheral(name)` a function taking one arg

1. Name of peripheral to remove, prefaced by hostname (format is hostname_peripheralname)

Removes the peripheral from the remotelib table

`peripheral.remotelib.subscribe(name,reason,exclusive)` a function taking three args and returning two values

1. Name of remote peripheral to subscribe to events from (format is hostname_peripheralname)
2. String for Keepalive ID, if you need to listen to multiple peripherals from the same host this must be unique for each subscription
3. Unused. Intent is that the other party will stop peripheral events from this peripheral on self but NYI

Returns:

1. Boolean Success(true) or failure(false)
2. String Reason for failure

`peripheral.remotelib.dump_remote()` a function returning 3 values

Returns:

1. Remote peripherals table where keys to metadata are full names (format is hostname_peripheralname)
2. Remote peripherals table where keys lead to tables with remote peripherals categorized by host
3. Remote peripherals table where keys lead to tables with remote peripherals categorized by type

Use is intended to be internal but is still exposed regardless.