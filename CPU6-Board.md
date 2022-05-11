# CPU6 Board
The CPU4 was the initial CPU design and was named the "CPU4" due to the fact that it was comprised of four separate cards: three CPU cards and one DMA card. The CPU5 integrated all of this into just two cards that were linked through connectors and filled up two slots. The CPU6 took the CPU5 design one step further and integrated it all onto a single board, using a complex multiwire design. The CPU6 uses the AM2900 series of chips along with microcode stored in a collection of ROMs to effectively emulate the original CPU4 TTL architecture. See the [ROM Backups](https://github.com/Nakazoto/CenturionComputer/wiki/ROM-Backups) page for copies of the ROM data. The overall construction and design is very, very similar to the [CMD Board](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board).

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/HiRes%20Photos/CPU6_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/HiRes%20Photos/CPU6_HiRes_Scan_Back.jpg)

# Multwire Construction
Multiwrie construction is essentially an early method of achieving essentially an 8 layer board. The Multiwire board starts with an already complex 4-layer board, featuring a ground and power plane, then an upper and lower copper plane, and then adds an additional four layers of enameled wire held in place by epoxy. This enables an incredible amount of chip density to be achieved, which is how the two-board CPU5 was miniaturized to just a single board.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/Multiwire_Simple.png)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW1.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW2.jpg)

This did however come with some drawbacks. The Multiwire boards are incredibly fragile. Any flexing can cause the internal enameled wire to snap, essentially severing a trace. Not only does this cause failures or erratic behavior, the fault is incredibly difficult to trace down and troubleshoot, especially so without a full-fledged schematic for the CPU6. 

# Instruction List and Microcode
A nearly full instruction list has been created based on some documentation that was found for the Eldorado Electrodata Corporation EE200 CPU, which we believe was a predecessor of the Centurion CPU4. The CPU5 and CPU6 do feature some differences, and we're not 100% certain what those differences are exactly yet, but as the machine becomes more and more usable, we are hopeful that we can nail down a complete instruction set. Click hte link below for more information.

[CPU6 Instructions](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions)

Additionally, the CPU6 uses the AM2900 architecture in conjunction with some pretty unique microcode to essentially emulate the CPU4 as well as introduce new instructions and capability all while remaining backwards compatible. The majority of the microcode work has been done by some very brilliant members on the Discord, most notably Sjsoftware, Chris Giorgi and Opposing_Solo.

[CPU6 Microcode](https://github.com/Nakazoto/CenturionComputer/wiki/Microcode)

# Basic Layout
Basic layout information here.

# Schematic
This schematic was reverse engineered through the incredible effort of Sjsoftware based solely on pictures and an uncanny level of intuition. 

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Schematics/CPU6schematic_20220501.png)

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

