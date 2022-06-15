# Printer Board
The Printer Board is a board designed to interface with multiple different printer interfaces. The board featured here is set up to interface with the Centronics 100 standard. However, through the use of several on board wire jumpers, the board could be modified to support different parallel or serial interfaces. Refer to the [Printer Peripheral](https://github.com/Nakazoto/CenturionComputer/wiki/Printer) page for more information on the printer this board is set up to interface with.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/HiRes%20Photos/PRT_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/HiRes%20Photos/PRT_HiRes_Scan_Back.jpg)

# Schematic
This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Schematics/Printer_Schema%20-%20Schematic.png)

One of the more interesting aspects of the printer board is how it uses interrupt control. This gave us a decent amount of insight into interrupt control and the interaction of the printer board with other boards through the backplane. This is a logic diagram of the interrupt control on the printer board.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Schematics/Interrupts.png)

Here are the Logisim files for different parts that were reverse engineered on the Printer board:

[Interrupt Control (Logisim)](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Schematics/Interrupts.circ)

[Interrupt Control (Logisim Evolution)](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Schematics/Interrupts_LE.circ)

[Addressing Control (Logisim Evolution)](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Schematics/Control.circ)

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

* 74LS199 - 8-bit Parallel in, Parallel out Shift Register - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Datasheets/74199.pdf)
* 74LS42 - 4-line BCD to 10-line Decimal Decoder - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Printer%20Board/Datasheets/74199.pdf)