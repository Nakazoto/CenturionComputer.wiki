# Memory Map
The Centurion system uses a 16-bit address to access memory. Some of this address space is dedicated for MMIO (Memory Mapped Input Output) or other differing functions. 

# Known MMIO Addresses
| Device &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Address &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Usage |
| ------------- | ------------- | ------------- |
| Backplane | FC00 - FDFF | Bootstrap ROM |
|           | FD00 | Initial PC on CPU reset | 
| | | |
| CMD Board | F808/F809 | CMD Registers |
| FFC Board | F800/F801 | Finch/Floppy Registers |
| | | |
| MUX Board 0 | F200 | MUX Port 0 status/control |
| MUX Board 0 | F201 | MUX Port 0 send/receive byte|
| MUX Board 0 | F202 | MUX Port 1 status/control |
| MUX Board 0 | F203 | MUX Port 1 send/receive byte|
| MUX Board 0 | F204 | MUX Port 2 status/control |
| MUX Board 0 | F205 | MUX Port 2 send/receive byte|
| MUX Board 0 | F206 | MUX Port 3 status/control |
| MUX Board 0 | F207 | MUX Port 3 send/receive byte|
| MUX Board 0 | F208 | Used by CRT driver in relation to `TX_DONE` interrupts |
| MUX Board 0 | F20A | Interrupt level (for `RX_DONE` interrupts?) |
| MUX Board 0 | F20B | Set to 0xe0 by CRT driver during init. Might enable TX done interrupts |
| MUX Board 0 | F20C | A write of `(board << 4 \| port << 1 + 1)` appears to force a `TX_DONE` interrupt for the port |
|           | F20D | WIPL and some standalone diagnostics write the unprocessed character here. <br> Might be a debug port, or for a different type of MUX board | 
| MUX Board 0 | F20E | Interrupt level (for RX_DONE interrupts?) CRT driver sets both Interrupt level registers to 6 |
| Multiple Mux boards | F20F | Interrupt Cause. Shared by all mux boards, Only the board with an interrupt responds. <br> Returns `board << 4 \| port << 1 \| cause`. Cause is 1 for `TX_DONE` and 0 for `RX_DONE`. | 
| MUX Board 1 | F21x | Repeat of above registers for a second MUX board. <br> except for Interrupt cause, which is shared by all mux boards.  |
| MUX Board Y | F2yx | And so on. <br> There is allocated space for upto 16 MUX boards |
| | | |
| DSK/DSK2 Board | F148 | Command register write (00: Read, 01: Write, 02: Seek, 03: RTZ (Return Track Zero), 04: Verify read, 05: Format write step 1, 06: Format write step 2) |
| DSK/DSK2 Board | F144/F145 | Hawk status register (00 30 = On cylinder and ready, 10 30 = Format error, 20 30 = sector address error, 40 30 = CRC error) |
| DSK/DSK2 Board | F143 | Hawk write bitmask (Only one bit of the byte can be set -> 01 = D0/P0, 02 = D0/P1, 04 = D1/P0, etc.) |
| DSK/DSK2 Board | F141/F142 | Sector address register (Two bytes in the following format -> Cyl#, Head#, Sector#; MSB(CCCC CCCC CCCH SSSS)LSB) |
| DSK/DSK2 Board | F140 | Unit select register (Count up on platters from 0 -> 00 = D0/P0, 01 = D0/P1, 02 = D1/P0, 03 = D1/P1, etc.) |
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