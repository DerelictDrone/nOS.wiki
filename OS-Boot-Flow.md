The flow from start to finish on entering nOS is thus:

1. CraftOS boots
2. CraftOS loads Shell
3. Shell loads startup.lua
4. startup.lua prompts user input for 5 seconds before replacing os.shutdown with a Bootloader for nOS and queues a terminate event, terminating Shell
5. CraftOS attempts to run os.shutdown before exiting
6. Bootloader replaces os.shutdown with the original shutdown and loads nOS' main.lua
7. nOS runs all .lua files under .os/patches in alphabetical order.
8. nOS spawns all Modules under .os/modules using the order in loadorder.txt
9. nOS' main event loop runs.