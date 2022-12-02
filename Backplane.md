# Backplane
The backplane for the original CPU4 model was very simple, however for the CPU5 and CPU6 models, the backplane gained additional logic for the newly positioned bootstrap ROM as well as interfacing with the front panel. The backplane shown here is for a CPU6 system.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/BUS_F_corrected.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/BUS_B_corrected.JPG)

# Schematic
This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/Schematics/BPN_Schema_v2.png)

It is important to note that the layout for the first slot is different than the rest. The first slot is reserved for the CPU6, the remaining slots are identical and the order of cards should not matter. However, there is a daisy chain interrupt pin that requires an unbroken string of cards to work appropriately (the pin is connected through the card and not through the backplane). 

Additionally, a NE567 is used to create a phase shifted sine wave based on the mains frequency for an internal clock.

# Connector Pinout
This is the connector pinout as best as we currently understand it.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CardEdgeConnectorPinout_v2.png)

# ROM Backups
The only ROM on the backplane is the TBP18S42 (or 6349) mask ROM that contains the bootstrap code for CPU5 and CPU6 systems.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/BPN_ROM_Loc.jpg)

| Board | Location | Usage | IC | Link |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| BPN | N/A | Bootstrap | TBP18S42 (6349) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/BPN-TBP18S42N) |

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

* 6309 ROM - 2,048 (256 x 8-bit) Read Only Memory - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/Datasheets/6309PROM.pdf)
* NE567 - Phase Locked Loop IC - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/Datasheets/NE567.pdf)