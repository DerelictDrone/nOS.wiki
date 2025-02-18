Replaces `os.pullEvent` and `os.pullEventRaw` with versions that will peek `io.stdin` for keys, chars, and `io.stdmouse` for mouse events.

***

For encoding a key event:

* Key Held, `key*-1` 
* Key Up, `key+0.5` (or any decimal value)
* Key Down, `key`

Write to stdin of program

***

For encoding a char event:

Write string to stdin of program

***

For encoding a mouse event:

Event types:
`d` == `mouse_drag`
`s` == `mouse_scroll`
`c` == `mouse_click`
`u` == `mouse_up`

Write 3 numbers as the args to event