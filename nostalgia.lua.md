Manages windows, provides an implementation of multishell

Requires:
`std_read.lua`

Blocks events:
* char
* key
* key_up
* mouse_click
* mouse_drag
* mouse_scroll
* mouse_up
* terminate


Bindings:
* pageDown - Previous Window
* pageUp - Next Window
* end - Lock shell switching by programs + bypass terminate event handlers

Breaking Changes:
* Multishell now uses PID numbers for set/get focus
* Multishell launch is replaced with os.spawn
* Terminals are 1 shorter than usual to fit the top bar, Mouse Events are translated downward by one to reflect this

Provides:

`io.registerHotkey(keycode,fn,force)` a function taking three args and returning three values

1. Key number
2. Function taking (held,up). Return true to allow keypress to pass
3. Bool, if true will replace an existing keybind

Returns:
1. True on success, False on failure
2. Error Message
3. PID of process that registered this keybind

Certain keybinds are set to be irreplaceable (the ones registered by nostalgia itself by default)

