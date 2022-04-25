# CPU6 Board
The CPU4 was the initial CPU design and was named the "CPU4" due to the fact that it was comprised of four separate cards: three CPU cards and one DMA card. The CPU5 integrated all of this into just two cards that were linked through connectors and filled up two slots. The CPU6 took the CPU5 design one step further and integrated it all onto a single board, using a complex multiwire design. The CPU6 uses the AM2900 series of chips along with microcode stored in a collection of ROMs to effectively emulate the original CPU4 TTL architecture. The overall construction and design is very, very similar to the [CMD Board](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board).

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/CPU_F.JPG)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/CPU_B.JPG)

# Multwire Construction
Multiwrie construction is essentially an early method of achieving essentially an 8 layer board. The Multiwire board starts with an already complex 4-layer board, featuring a ground and power plane, then an upper and lower copper plane, and then adds an additional four layers of enameled wire held in place by epoxy. This enables an incredible amount of chip density to be achieved, which is how the two-board CPU5 was miniaturized to just a single board.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/Multiwire_Simple.png)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW1.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW2.jpg)

This did however come with some drawbacks. The Multiwire boards are incredibly fragile. Any flexing can cause the internal enameled wire to snap, essentially severing a trace. Not only does this cause failures or erratic behavior, the fault is incredibly difficult to trace down and troubleshoot, especially so without a full-fledged schematic for the CPU6. 

# Basic Layout
Basic layout information here.

# Schematic
This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

