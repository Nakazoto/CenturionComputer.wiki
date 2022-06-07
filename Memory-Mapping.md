# Memory Map
The Centurion system uses a 16-bit address to access memory. Some of this address space is dedicated for MMIO (Memory Mapped Input Output) or other differing functions. 

# Known MMIO Addresses
| Device &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Address &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Usage |
| ------------- | ------------- | ------------- |
| Backplane | FC00 - FDFF | Bootstrap ROM |
| | | |
| CMD Board | F808/F809 | CMD Registers |
| FFC Board | F800/F801 | Finch/Floppy Registers |
| | | |
| MUX Board | F200 | MUX Port 0 send/receive byte|
| MUX Board | F201 | MUX Port 0 status/control |
| | | |
| DSK/DSK2 Board | F148 | Command register write (00: Read; 01: Write; 02: Seek; 03: RTZ (Return Track Zero)) |
| DSK/DSK2 Board | F145 | Hawk status register () |
| DSK/DSK2 Board | F144 | Hawk status register (Disk format = 16 (400 byte) sectors / track; 2 tracks / cyl.; 405 cyl. (810 tracks / platter = 5MB) ) |
| DSK/DSK2 Board | F141/F142 | Sector address register (Cyl#, Head#, Sector#; MSB(CCCCCCCCCCCHSSSS)LSB) |
| DSK/DSK2 Board | F140 | Unit select register (00: drive 0, platter 0; 01: drive 0, platter 1; etc.) |
| | | |
| DIAG Board | F110 | Read DIP switch, write to HEX displays |
| DIAG Board | F10E / F10F | Decimal point 4 set/clear |
| DIAG Board | F10C / F10D | Decimal point 3 set/clear |
| DIAG Board | F10A / F10B | Decimal point 2 set/clear |
| DIAG Board | F108 / F109 | Decimal point 1 set/clear |
| DIAG Board | F107 | Blank hex displays |
| DIAG Board | F106 | Unblank hex displays |
| | | |
| PRT Board | F0E0 - F0EF | Printer Related |

# Current Map
This is our best estimation of the full memory map currently. This could be wildly incorrect and is most definitely missing a lot, but it's a solid start. Right click and open in a new tab or download for the full resolution version.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MemoryMap.png)