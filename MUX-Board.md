# Multiplexer Boards 
The Multiplexer (MUX) boards are the primary source of communication with the human. There was a lot of inconsistency in the data terminal world in the 70s and 80s as things were rapidly changing, so the MUX boards are capable of communicating in both RS-232 as well as Current Loop depending on the revision. The revision can be identified by the location of the crystal oscillator. Later revision boards had the crystal oscillator in the center of the board and these were capable of both RS-232 and current loop. Early revision boards, like the one pictured below, had the oscillator near Port 4 and were RS-232 only. The ADDS Regent 200 Terminal used with the Centurion system here is capable of both Current Loop and RS-232 and we do have an early revision board in the collection, but so far we have only tested with RS-232. Each MUX board contains four ports and multiple MUX boards can be used in parallel (at least/most 2?) to allow more users on to the system. 

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/HiRes%20Photos/MUX_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/HiRes%20Photos/MUX_HiRes_Scan_Back.jpg)

# Port capabilities
Port 0: Default 9600 baud, can be set up to ???

Port 1: Default 9600 baud??, can be set up to ???

Port 2: Default 9600 baud??, can be set up to ???

Port 3: Default 300 baud, can be changed??


# Schematic
Meisaka is doing incredible work to reverse engineer the MUX board. It's stunning what's been accomplished so far, without having the actual hardware at hand!

[Meisaka's Github](https://github.com/Meisaka/CenMiniCom/tree/main/MUX)

Right click and "Save As..." or "Open Image in New Tab" to see full resolution of schematics. Visit their Github for the original files to the most up to date and highest resolution files.

Meisaka's WIP Schematic:
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/Schematics/Meisaka_MUXSchema_v2.png)


# Notable ICs
Here is a list of notable ICs used on the MUX board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

[IM6402](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/Datasheets/IM6402.pdf) - the UART chip, around which the board is built.