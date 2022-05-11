# Pin Connections
We are currently working through reverse engineering the CPU6 board as best as we can. Since it is almost impossible to check every connection, we are instead focusing on tracing as many connection visually as possible, and then the big question marks that can't be visually confirmed will be listed here for me to beep out with the multimeter as time permits. Since there are likely more than 1,000 potential connection points for each individual pin, it is incredibly important to have a general area to help me search. 

If you want to double check how the reverse engineering process is going, please check in with Sjsoftware, Meisaka or Chris Giorgi on the Discord. 

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| A15.11 | Column A | |
| | |
| B1.7 | B6.7 | B6.7 |
| B1.10 | Possibly ground or +5V | GND |
| B1.12 | B3, A4 | B3.5 |
| B1.13 | B3, A4 | B3.11 |
| B1.14 | B3, A4 | B3.14 |
| | |
| C11.2 | GND or pin 1 | |
| C11.3 | C12 14, 13, 12, 11| |
| C11.4 | C12 14, 13, 12, 11| |
| C11.5 | | |
| C11.6 | C12 14, 13, 12, 11| |
| C12.2 | GND or pin 1 | |
| C12.3 | C11 14, 13, 12, 11 | |
| C12.4 | C11 14, 13, 12, 11 | |
| C12.5 | C11 14, 13, 12, 11 | |
| C12.6 | C11 14, 13, 12, 11 | |
| C12.15 | GND | |
| C13.2 | 2 chip radius from D12 (basic gates) | |
| C14.1 | stop if found: D6, D5, D4, E7, E6, E5, F6, J13-9, K13, H11 | |
| C14.3 | C15 output pins 11-14| |
| C14.6 | C15 output pins 11-14| |
| C14.10 | C15 output pins 11-14| |
| C14.11 | C13 pin 15 | |
| C14.13 | C15 output pins 11-14| |
| C15.1 | K5 pin 2 or 15, H11 outputs, K11 outputs | |
| C15.2 | | K5 pin 2 or 15, H11 outputs, K11 outputs | 
| C15.3 | AM2901s 36-39 or C9 output pins | |
| C15.4 | AM2901s 36-39 or C9 output pins | |
| C15.5 | AM2901s 36-39 or C9 output pins | | 
| C15.6 | AM2901s 36-39 or C9 output pins | |
| C15.10 | VCC | |
| | |
| D10.2 | K5 pin 2 or 15, H11 outputs, K11 outputs, 2 chip radius (basic gates) | |
| D10.3 | K5 pin 2 or 15, H11 outputs, K11 outputs, 2 chip radius (basic gates) | |