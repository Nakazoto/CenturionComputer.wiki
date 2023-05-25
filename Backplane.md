# 14-Slot Backplane
The backplane for the original CPU4 model was very simple, however for the CPU5 and CPU6 models, the backplane gained additional logic for the newly positioned bootstrap ROM as well as interfacing with the front panel. The backplane shown here is for a CPU6 system.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/BUS_F_corrected.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/BUS_B_corrected.JPG)

## Schematic
This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Backplane%20Board/Schematics/BPN_Schema_v2.png)

It is important to note that the layout for the first slot is different than the rest. The first slot is reserved for the CPU6, the remaining slots are identical and the order of cards should not matter. However, there is a daisy chain interrupt pin that requires an unbroken string of cards to work appropriately (the pin is connected through the card and not through the backplane). 

Additionally, a NE567 is used to create a phase shifted sine wave based on the mains frequency for an internal clock.

## Connector Pinout
This is the connector pinout as best as we currently understand it.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CardEdgeConnectorPinout_v2.png)

# 7-Slot Backplane
The 7-slot backplane was used in desk systems and sized such that a more compact design could be achieved. This particular backplane is for a CPU5 system, and may therefore be a little different than a CPU6 backplane.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

PICTURES FORTHCOMING

## Schematic
There is no schematic for the 7-slot backplane as yet.

# 4-Slot Backplane
The 4-slot backplane was used only for the [Micro Plus](https://github.com/Nakazoto/CenturionComputer/wiki/MicroPlus-and-PC) systems, and usually contained a [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board), [128k MEM](https://github.com/Nakazoto/CenturionComputer/wiki/MEM-Board), [MUX](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board), and [FFC](https://github.com/Nakazoto/CenturionComputer/wiki/FFC-Board). This particular 4-slot backplane is out of the Micro Plus system on display at the [Vintage Geek Museum](https://vintagegeek.com/) in Tennessee. 

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

PICTURES FORTHCOMING

## Schematic
There is no schematic for the 4-slot backplane as yet.

# ROM Backups
The only ROM on the backplane is the TBP18S42 (or 6349) mask ROM that contains the bootstrap code for CPU5 and CPU6 systems.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/BPN_ROM_Loc.jpg)

| Board | Location | Usage | IC | Link |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| BPN | N/A | Bootstrap | TBP18S42 (6349) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/BPN-TBP18S42N) |