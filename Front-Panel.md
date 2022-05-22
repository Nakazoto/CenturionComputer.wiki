# Front Panel and PCB
The front panel is the user's primary interaction with the computer aside from the data terminal. There are three push buttons on the front left side. R/F selects between (R)emovable platter and (F)ixed platter. Load Opsys loads the operating system. Select does... something. However, both OpSys and Select do enact a reset upon the CPU6. There are 30 LEDs on the front to display the address, interrupt level, map (?), flags, and cpu run status.
The front panel has two ribbon cables connected to it. One from the [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) and one from the [CPU6 Board](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board).

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/Photos/Skinny.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/HiRes%20Photos/FP_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/HiRes%20Photos/FP_HiRes_Scan_Back.jpg)

# LED Explanation
* ADDRESS - This displays the 16-bit memory address
* LVL - This displays the current interrupt level
* MAP - I am unclear as to what exactly this is displaying, however, we are fairly confident ABT means Abort
* FLMV - These display the status of the flags. F: Fault, L: Link, M: Minus, V: Value
* RUN/HALT - Simply shows whether the CPU is RUNning or HALTed

# Additional Information
It is important to note that the Centurion system is an evolution of the ElDorado Electrodata EE200 minicomputer from the early '70s. While that machine featured a very different front panel, most of the functionality on that panel was relocated to a set of DIP switches on the [CPU6 Board](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board). Most notably, the four sense switches are still present, and in fact are used to force the bootstrap loader to jump to the [DIAG board](https://github.com/Nakazoto/CenturionComputer/wiki/Diagnostic-Board) ROM data.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/Photos/EE200_FP.jpg)

# Schematic
This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/Schematics/FrontPanelSchema.png)

# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

* 74LS123 - Retriggerable monostable multivibrators - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Front%20Panel/Datasheets/sn54123.pdf)