# History
The original system with the architecture was designed and built at Computer Development Inc. between 1968 and 1970 by Richard Pasternak. Pasternak had previously designed several other minicomputers including the Varian 520I and Micro Systems model 800/810. This appears to have been part of a contract with Eldorado Electrodata Inc. Deliveries began in August 1970. Shortly after the release of the CD-200 system Pasternak became a vice president of Eldorado Electrodata and the machine from that point onwards only appears to have been marketed and produced by Eldorado. Leigh Brite, the director of engineering at Eldorado also describes himself as having been involved in the design.

The original processor was three boards that attached to a backplane bus with all the slots identical (unusual for the period). The bus is asynchronous to allow for different memory types and has a single address space for memory and I/O devices. 

Unlike many vendors Eldorado actively marketed and sold hardware and boards to OEM vendors rather than only selling or leasing complete bundled systems as most minicomputer businesses did.

On Dec 2nd 1975, somewhere after Eldorado's fall from grace after serious problems with their calculator line, the minicomputer division was sold to Anderson Jacobson, a business that started in acoustic couplers and modems and had extended to many other peripherals some of which seem to be the same as Eldorado and Warrex sold. From somewhat earlier in 1975 Anderson advertised a turnkey accounting minicomputer that looks remarkably similar to the EE/Warrex machines.

Anderson Jacobson in turn sold the minicomputer rights to IPC and then on to Computer Development Inc. Whether that was the rights returning to Richard Pasternak is unknown.

However, prior to that, Warrex and two other companies had signed agreements with Eldorado such that if Eldorado went bankrupt they would receive the rights to produce and sell the EE200 technology. The Centurion CPU4 was based on the EE200 and that ISA continued on into the CPU5 and CPU6. 

# Known Cards
This is a list of currently all known cards, though we only have detailed information on a portion of these.The part number of the card indicates the chronological design. For example, card 01001 is the DSK/AUT card and was the very first card that Centurion designed. Card 01133 is the CMD card and was the 133rd unique Centurion designed card. Every PCB designed got a part number, including the PCBs for the front panel or any equipment that wasn't in the card cage. 

## Known Part Numbers
| PN | Card | Notes |
| --------------- | ------------------ | --------------- |
| 01001 | [DSK/AUT](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards) | Disk controller for [CDC Hawk Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Hawk-Drive) |
| 01002 | [DSK II](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards) | Disk controller for [CDC Hawk Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Hawk-Drive) |
| 01003 | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 32K DRAM memory card |
| 01006 | [PRT](https://github.com/Nakazoto/CenturionComputer/wiki/PRT-Board)| Parallel printer controller card for [ODEC Line Printer](https://github.com/Nakazoto/CenturionComputer/wiki/Printer) |
| 01022 | [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) | TTL half of CPU5 processor card |
| 01024 | [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) | AM2901 half of CPU5 processor card |
| 01026 | [MUX](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board) | Four-port RS-232/current loop MUX card |
| 01032 | [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) | 14-slot backplane used in standard cabinet systems |
| 01033 | [Front Panel](https://github.com/Nakazoto/CenturionComputer/wiki/Front-Panel) | LED panel for [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board)/[CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) that shows address, lvl, etc. |
| 01037 | [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) | Daughter board with AMD SRAM chips to replace discontinued TI SRAM |
| 01038 | [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) | Daughter board that contains jumper configurations |
| 01039 | [Front Panel](https://github.com/Nakazoto/CenturionComputer/wiki/Front-Panel) | Button panel for [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board)/[CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) that has R/F, OPSYS, and SELECT |
| 01062 | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 128K DRAM memory card |
| 01070 | [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) | 7-slot backplane used in desk based systems |
| 01081 | [DIAG](https://github.com/Nakazoto/CenturionComputer/wiki/Diagnostic-Board) | Low production diagnostic board for technicians |
| 01103 | [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) | 4-slot backplane used in [Micro Plus](https://github.com/Nakazoto/CenturionComputer/wiki/MicroPlus-and-PC)systems |
| 01119 | [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) | Multiwire AM2901 based CPU6 processor card |
| 01123 | [FFC](https://github.com/Nakazoto/CenturionComputer/wiki/FFC-Board) | TTL half of controller card for CDC [Floppy](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Floppy-Drive)/[Finch](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Finch-Drive) drives |
| 01127 | [FFC](https://github.com/Nakazoto/CenturionComputer/wiki/FFC-Board) | AM2901 half of controller card for CDC [Floppy](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Floppy-Drive)/[Finch](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Finch-Drive) drives |
| 01133 | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Multiwire AM2901 based controller for CDC [CMD drives](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Phoenix-Drive) (Phoenix, Lark, etc.) |

## Unknown Part Numbers 
| PN | Card | Notes |
| --------------- | ------------------ | --------------- |
| 01--- | CPU4 | First card of the CPU4 processor |
| 01--- | CPU4 | Second card of the CPU4 processor |
| 01--- | CPU4 | Third card of the CPU4 processor |
| 01--- | CPU4 | Fourth card of the CPU4 processor - DMA card |
| 01--- | [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) | First card of two-card based version of CPU6 similar to [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) |
| 01--- | [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) | First card of two card based version of CPU6 similar to [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | First card of AM2901 based, firecode checksum CMD controller |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Second card of AM2901 based, firecode checksum CMD controller |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Third card of AM2901 based, firecode checksum CMD controller |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | First sub-card of firecode checksum CMD controller in separate box |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Second sub-card of firecode checksum CMD controller in separate box |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Third sub-card of firecode checksum CMD controller in separate box |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Fourth sub-card of firecode checksum CMD controller in separate box |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | First card of AM2901 based, new CMD controller (similar to multiwire model) |
| 01--- | [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) | Second card of AM2901 based, new CMD controller (similar to multiwire model) |
| 01--- | FC? | AM2901 half of four-floppy disk controller card |
| 01--- | FC? | TTL half of four-floppy disk controller card |
| 01--- | FTC? | AM2901 half of streaming tape and finch drive controller card |
| 01--- | FTC? | TTL half of streaming tape and finch drive controller card |
| 01--- | TAP? | Paper tape reader interface card for Litton data tapes (internal use only) |
| 01--- | [MUX](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board) | Eight-port RS-232 MUX card (not programmable) |
| 01--- | [MUX](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board) | AM2901 smart MUX (never made it to production) |
| 01--- | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 4K Core memory card (CPU4 only) |
| 01--- | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 16K DRAM memory card (Fedder supplied) |
| 01--- | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 16K DRAM memory card (Centurion produced) |
| 01--- | [MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board) | 64K DRAM memory card |

# CPU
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
* [CPU6 Board](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board)
    * [Instructions](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions)
    * [Reconstructions](https://github.com/Nakazoto/CenturionComputer/wiki/Reconstructions)
* [DSK/AUT and DSKII Boards](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards)
* [CMD Board](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board)
* [FFC Board](https://github.com/Nakazoto/CenturionComputer/wiki/FFC-Board)
* [MEM Board](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board)
    * [Memory Mapping](https://github.com/Nakazoto/CenturionComputer/wiki/Memory-Mapping)
* [MUX Board](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board)
* [PRT Board](https://github.com/Nakazoto/CenturionComputer/wiki/PRT-Board)
* [DIAG Board](https://github.com/Nakazoto/CenturionComputer/wiki/Diagnostic-Board)
* [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane)
* [Front Panel](https://github.com/Nakazoto/CenturionComputer/wiki/Front-Panel)