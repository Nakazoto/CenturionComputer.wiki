# History
There were several different revisions of hardware used by Centurion throughout the years. 

CPU:

The CPU4 was the initial CPU design and was named the "CPU4" due to the fact that it was comprised of four separate cards: three CPU cards and one DMA card. The CPU5 integrated all of this into just two cards that were linked through connectors and filled up two slots. The CPU6 took the CPU5 design one step further and integrated it all onto a single board, using a complex multiwire design. It is important to note that although the CPU5 and CPU6 had subsequent upgrades in terms of speed an functionality, they are, at their core, a hardware emulation of the old TTL CPu4 architecture using the AM2900 series of chips and microcode ROMs.

Memory:

Initially, the memory was comprised of a 32k core memory card. We have very little information and no photos of this card. Later this was upgraded to use 4116 DRAM and the penultimate design was a 128k memory board, and two of these boards could be used for 256k of RAM.

Drive Control:

The primary drive used by Centurion seems to be the CDC manufactured Hawk drive. However, they also used a Sykes tape drive, a CDC Phoenix drive, a CDC Finch drive, and an 8" Floppy Drive. These came in various sizes and configurations. Refer to the Drive Peripherals page for more information on the drives themselves. For the Hawk drive, there were two cards used for control: DSK/AUT and DSKII. The DSK/AUT board also contained the bootstrap ROM, which was moved to the backplane for CPU5 and CPU6 computer. For the Phoenix Drive, there is just one card used for control: CMD. The CMD card uses the AM2901 bit-slice ALU and a multiwire PCB, similar to the CPU6 card. For the Floppy and Finch drives, one dual thick card is used: FFC. The FFC card is very similar to the CMD card, except it is split up across two dual-sided PCBs connected to each other and filling up one slot.

Communication:

The MUX card was used for communication with the terminal. Currently, very little is known about the MUX card and it's history throughout the years.

Peripherals:

The only peripheral card we have come across is the Printer card, used to interface with a line printer. 

# Links
* [Instructions](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions)
* CPU6 Board
* DSK/AUT and DSKII Boards
* CMD Board
* MEM Board
* MUX Board
* [PRT Board](https://github.com/Nakazoto/CenturionComputer/wiki/PRT-Board)
* FFC Board
* [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane)
* Front Panel
* [DIAG Board](https://github.com/Nakazoto/CenturionComputer/wiki/Diagnostic-Board)
