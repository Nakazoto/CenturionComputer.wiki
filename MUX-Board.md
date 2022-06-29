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
No schematic has been traced out for the MUX boards as of yet.


# Notable ICs
Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

[IM6402](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/Datasheets/IM6402.pdf) - the UART chip, around which the board is built.