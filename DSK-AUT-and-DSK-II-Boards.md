# DSK AUT and DSK II Boards
The DSK AUT and DSK II board work in tandem to control the CDC 9427H Hawk drive. Furthermore, the DSK AUT, which stands for Disk Autoload, board also contains an MM1702 EPROM that has the bootstrap code for the CPU4 systems. The cards are still usable in CPU5 and CPU6 systems, however the EPROM is disabled as the bootstrap code is now contained on the [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane).  

# DSK / AUT
This is the Disk/Autoload board. The EPROM located in the center indicates that this is an early board revision. Later revisions that were intended only for use with CPU5 and CPU6 systems are largely identical, but do not contain the EPROM chip.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Drive%20Control%20Boards/HiRes%20Photos/DSK1_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Drive%20Control%20Boards/HiRes%20Photos/DSK1_HiRes_Scan_Back.jpg)

# DSK II
This is the Disk II board. As of this moment, very little is known about the DSKII board itself.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Drive%20Control%20Boards/HiRes%20Photos/DSK2_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Drive%20Control%20Boards/HiRes%20Photos/DSK2_HiRes_Scan_Back.jpg)

# MMIO Control
The Hawk drive can be controlled via direct Memory Mapped Input Output (MMIO) addressing. Below is a table of the specific addresses and their functions.

| Address | Usage |
| ------------- | ------------- |
| F148 | Command register write (00: Read; 01: Write; 02: Seek; 03: RTZ (Return Track Zero)) |
| F145 | Hawk status register () |
| F144 | Hawk status register (Disk format = 16 (400 byte) sectors / track; 2 tracks / cyl.; 405 cyl. (810 tracks / platter = 5MB) ) |
| F141/F142 | Sector address register (Cyl#, Head#, Sector#; MSB(CCCC CCCC CCCH SSSS)LSB) |
| F140 | Unit select register (00: drive 0, platter 0; 01: drive 0, platter 1; etc.) |

# Schematics
No schematics have been reverse engineered for this board at this time.

# ROM Backups
The only ROM on the DSK/AUT board is the MM1702 Ceramic EPROM in the center of the board that contains the bootstrap code for CPU4 systems. The DSK/AUT and DSKII board work in tandem to interface with the [CDC Hawk Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Hawk-Drive).

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/DSK_ROM_Loc.jpg)

| Board | Location | Usage | IC | Link |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| DSK/AUT | E4 | Bootstrap | MM1702 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/DSK_E4) |

And here's a closeup of the die on the ROM simply because I think it looks awesome:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Drive%20Control%20Boards/IMG_3136.JPG)

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.
