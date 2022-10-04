# TOS - Test Operating System
TOS is essentially just a memory monitor that allows a technician debugging the system to modify memory locations, write custom programs to confirm operation of peripherals, or otherwise peek and poke every aspect of the machine. There are two different versions of TOS available.

# DIAG TOS
DIAG TOS is a bare bones memory monitor inlcuded on the ROMs of the DIAG board. It allows al lteh basic functionality needed, but lacks a lot of quality of life features.

| Command | Operation |
| ------- | ------- |
| M#### | Modify the value stored at memory location 0x#### | 
| G#### | Got to memory location 0x#### and start executing | 

# TOS6
TOS6 is a much more in-depth version of TOS, including more features, however it is only usable on CPU6 systems.

| Command | Operation |
| ------- | ------- |
| O#### | Offset from end of program to beginning of debug utility |
| G | Restart/continue program from last trap |
|||
|||
|||
|||
|||
|||
||
||
||
||
||
||
||