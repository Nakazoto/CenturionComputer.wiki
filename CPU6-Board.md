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


# Basic Layout and Micro-architecture
The Centurion CPU6 is a [microcoded](https://en.wikipedia.org/wiki/Microcode) architecture. It uses two Am2909s and one Am2911 microcode sequencers to form an 11-bit microcode address. That address drives seven 1kB EPROMs to produce a 56-bit [microword](https://github.com/Nakazoto/CenturionComputer/wiki/Microcode). The microword drives the inputs of a pipeline register. The pipeline register produces register/bus enables, Am2901 ALUs control signals, sequencer multiplexer signals, sequencer next address, and an 8-bit constant.

Below is a diagram of the CPU6 data path with enable signals. The enable signals are all generated from the microsequencer pipeline register under microprogram control.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Schematics/Layout.png)

[Click this link for more information on the Micro-architecture](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Micro-architecture).

# Schematic
Sjsoftware and Meisaka are doing incredible work to reverse engineer the CPU6. We're getting close enough that repair is becoming viable if necessary, and we're honestly not far away from getting working hardware emulations. Their work has been absolutely mind-blowing, and it's stunning what they've been capable of.

[Sjsoftware's Github](https://github.com/sjsoftware/centurion-cpu6)

[Meisaka's Github](https://github.com/Meisaka/CenMiniCom)

Right click and "Save As..." or "Open Image in New Tab" to see full resolution of schematics. Visit their Github for the original files to the most up to date and highest resolution files.

Sjsoftware's WIP Schematic:
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Schematics/CPU6schematic_20220501.png)

Meisaka's WIP Schematic:
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Schematics/MeisakaSchema.png)

# Notable ICs
Here is a list of notable ICs used on the CPU6 with links to their datasheets. Standard 7400 series logic chips are not included in this list.

