# Memory Map
The Centurion system uses a 16-bit address to access memory. Some of this address space is dedicated for MMIO (Memory Mapped Input Output) or other differing functions. This is our best estimation of the full memory map currently. This could be wildly incorrect and is most definitely missing a lot, but it's a solid start. Right click and open in a new tab or download for the full resolution version.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MemoryMap_1.png)

# Known MMIO Addresses
## FC00 ~ FDFF -> [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane)
* FD00 -> Initial PC on CPU reset
* FC00 - FDFF -> Bootstrap ROM

## F140 ~ F14F -> [DSK1/DSK2 Hawk Drive Controller](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards)
* F148 -> Hawk Command Register
  * 00: Read  
  * 01: Write
  * 02: Seek
  * 03: RTZ 
  * 04: Verify read
  * 05: Format command step 2
  * 06: Format command step 1 

* F144/F145 -> Hawk Status Register
  * F144: Read Status	
    * 0000 0000 = All good
    * 0001 0000 = Format error
    * 0010 0000 = Sector address error
    * 0100 0000 = CRC error
    * 1000 0000 = Timeout error
  * F145: Drive Status (Bits can be combined)
    * 0000 0001 = Seek complete from drive 1
    * 0000 0010 = Seek complete from drive 2
    * 0000 0100 = Seek complete from drive 3
    * 0000 1000 = Seek complete from drive 4
    * 0001 0000 = Drive ready
    * 0010 0000 = On cylinder
    * 0100 0000 = Write Enable on?
    * 1000 0000 = Write Protect on		

* F143 -> Write bit mask
  * 0000 0001 = Drive 1, Platter 0
  * 0000 0010 = Drive 1, Platter 1
  * 0000 0100 = Drive 2, Platter 0
  * 0000 1000 = Drive 2, Platter 1
  * 0001 0000 = Drive 3, Platter 0 
  * 0010 0000 = Drive 3, Platter 1 
  * 0100 0000 = Drive 4, Platter 0 
  * 1000 0000 = Drive 4, Platter 1 
		
* F141/F142 -> Sector address register
  * 00CC CCCC CCCH SSSS (C = Cylinder, H = Head, S = Sector)
    * 0000 1110 010.0 0101 = Cylinder 0x72, Head 0, Sector 0x5 
    * 0011 0010 000.1 1010 = Cylinder 0x190, Head 1, Sector 0xA

* F140 -> Unit select register (will read with "F" in high byte)
  * 0000 0000 = Drive 1, Platter 0
  * 0000 0001 = Drive 1, Platter 1
  * 0000 0011 = Drive 2, Platter 0
  * 0000 0100 = Drive 2, Platter 1
  * 0000 0101 = Drive 3, Platter 0
  * 0000 0110 = Drive 3, Platter 1
  * 0000 0111 = Drive 4, Platter 0
  * 0000 1000 = Drive 4, Platter 1

## F200 ~ F2FF -> [MUX Boards](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board)
* UPDATE ME!

## F106 ~ F110 -> [DIAG Board (When installed)](https://github.com/Nakazoto/CenturionComputer/wiki/Diagnostic-Board)
* F110 -> Read DIP switch, write to HEX displays
* F10E / F10F -> Decimal point 4 set/clear
* F10C / F10D -> Decimal point 3 set/clear
* F10A / F10B -> Decimal point 2 set/clear
* F108 / F109 -> Decimal point 1 set/clear
* F107 -> Blank hex displays
* F106 -> Unblank hex displays

## F0E0 - F0EF -> [Printer Board](https://github.com/Nakazoto/CenturionComputer/wiki/PRT-Board)
* Still unknown