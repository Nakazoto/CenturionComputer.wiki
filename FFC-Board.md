# FFC Board
FFC stands for "Finch Floppy Controller," which means that this board is a controller board for both the CDC Finch Drive as well as a CDC Floppy drive. I believe a single FFC card could control up to three drives using a 50-pin ribbon cable and a 26-pin ribbon cable. However currently, I am unsure on what exact combinations could be supported. A common configuration was two floppy drives and a Finch drive. As long as the Finch was the final drive in the daisy chain. It is plausible that three floppy drives, three Finch drives, or any combination was supported.

The FFC card is actually composed of two cards connected through five connectors oriented between the boards. The connectors are actually just IC sockets soldered into place, and then there are five screws (four at the corners, one offset from center) that hold both boards firmly together. Only one board has the card edge connector. Even though the board only occupies one slot and one connector on the backplane, it is wide enough that no other cards can be placed in the next slot. This construction was done because this board uses the same AM2901 bit-slice architecture as the [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) and [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) boards, however it does not utilize the multiwire construction technique. Using just standard two-layer boards would not allow the same density possible as multiwire, which resulted in the ICs having to be split across two boards.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/FFC%20Board/HiResPhotos/FFC_Pri_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/FFC%20Board/HiResPhotos/FFC_Pri_HiRes_Scan_Back.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/FFC%20Board/HiResPhotos/FFC_Sec_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/FFC%20Board/HiResPhotos/FFC_Sec_HiRes_Scan_Back.jpg)

# AM2901 Micro-architecture
The architecture of the FFC board is very similar to the [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) and [CMD](https://github.com/Nakazoto/CenturionComputer/wiki/CMD-Board) boards, utilizing an AM2901 based [microcoded](https://en.wikipedia.org/wiki/Microcode) architecture, with the microcode stored in a series of ROM chips. Unfortunately, as of this moment, very little is known about the FFC architecture or internal design.

# Basic Layout
Basic layout information here.

# Schematic
We are experiencing a fault related to, we believe, the Read Enable pin. As such, we have started to schematic reverse engineering based around that specific pin. This schematic is still very much so a work-in-progress, and only represents all the chips that could influence just that one pin.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/FFC%20Board/Schematics/ReadEnable%20-%20Schematic.png)

# ROM Backups
The FFC board contains 12 ROMs in total, 9 on the primary board, and 3 on the secondary board. There was a lot of water damage around the H6, H7 and H8 area on the board, and the ROMs were in rough shape. Getting clean reads was spotty at best, but I believe that the data shown here is all correct. With the exception of ROM A3. It did not have any water damage, but refused to put out any meaningful data.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/FFC_F_ROM_Loc.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/FFC_B_ROM_Loc.jpg)

| Board | Location | Usage | IC | Link |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| FFC | H1 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H1) |
| FFC | H2 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H2) |
| FFC | H3 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H3) |
| FFC | H4 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H4) |
| FFC | H5 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H5) |
| FFC | H6 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H6) |
| FFC | H7 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H7) |
| FFC | H8 | Microcode | 82S181 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_H8) |
| FFC | A3 | Microcode/Logic? | TBP18S030 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC_A3(Bad)) |
| FFC | A4 | Microcode/Logic? | TBP28L22 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC(B)_A4) |
| FFC | B3 | Microcode/Logic? | TBP18S030 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC(B)_B3) |
| FFC | J7 | Microcode/Logic? | TBP18S030 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/FFC(B)_J7) |

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.