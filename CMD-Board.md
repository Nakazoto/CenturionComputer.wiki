# CMD Board
The CMD board is the primary control board for the [CDC Phoenix Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Phoenix-Drive). The CMD board uses the AM2900 series of chips along with microcode stored in a collection of ROMs, much like the [CPU6 Board](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board). In order to realize the level of chip density necessary to keep the CMD board contained to a single board, it uses a very complex Multiwire PCB design.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CMD%20Board/HiRes%20Photos/CMD_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CMD%20Board/HiRes%20Photos/CMD_HiRes_Scan_Back.jpg)

# Multwire Construction
Multiwrie construction is essentially an early method of achieving essentially an 8 layer board. The Multiwire board starts with an already complex 4-layer board, featuring a ground and power plane, then an upper and lower copper plane, and then adds an additional four layers of enameled wire held in place by epoxy. This enables an incredible amount of chip density to be achieved, which is how the CMD board can only be a single board as opposed to the [DSK/AUT and DSKII Boards](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-Boards), which take up two full slots.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/Multiwire_Simple.png)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW1.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/CPU6%20Board/Photos/MW2.jpg)

This did however come with some drawbacks. The Multiwire boards are incredibly fragile. Any flexing can cause the internal enameled wire to snap, essentially severing a trace. Not only does this cause failures or erratic behavior, the fault is incredibly difficult to trace down and troubleshoot, especially so without a full-fledged schematic for the CMD board. 

# Basic Layout
At this moment, we do not know anything about the basic layout of the CMD board.

# Schematic
No schematics have been reverse engineered for this board at this time.

# ROM Backups
The CMD board contains 11 ROMs in total that make up the microcode for interfacing with the [CDC Phoenix Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Phoenix-Drive). 
It should be noted that these ROM files look very suspect. It is highly likely that some or all of the ROM files are bad or corrupt in some way.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/Annotated/CMD_ROM_Loc.jpg)

| Board | Location | Usage | IC | Link |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| CMD | A7 | Microcode | TBP18S030 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_A7) |
| CMD | B3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_B311) |
| CMD | C3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_C311) |
| CMD | D3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_D311) |
| CMD | DC3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_DC311) |
| CMD | E3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_E311) |
| CMD | ED3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_ED311) |
| CMD | F3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_F311) |
| CMD | HF3 | Microcode | TBP28S86AN | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_HF311) |
| CMD | F12 | Microcode | 6309 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_F12-11) |
| CMD | H15 | Microcode | TBP18S030 | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Z.%20ROM%20Backup/CMD_H15) |

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.