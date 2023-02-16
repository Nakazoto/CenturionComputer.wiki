# Multiplexer Boards 
The Multiplexer (MUX) boards are the primary source of communication with the human. There was a lot of inconsistency in the data terminal world in the 70s and 80s as things were rapidly changing, so the MUX boards are capable of communicating in both RS-232 as well as Current Loop depending on the revision. The revision can be identified by the location of the crystal oscillator. Later revision boards had the crystal oscillator in the center of the board and these were capable of both RS-232 and current loop. Early revision boards, like the one pictured below, had the oscillator near Port 4 and were RS-232 only. The ADDS Regent 200 Terminal used with the Centurion system here is capable of both Current Loop and RS-232 and we do have an early revision board in the collection, but so far we have only tested with RS-232. Each MUX board contains four ports and multiple MUX boards can be used in parallel (at least/most 2?) to allow more users on to the system. 

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/HiRes%20Photos/MUX_HiRes_Scan_Front.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/HiRes%20Photos/MUX_HiRes_Scan_Back.jpg)

# Port capabilities
* Port 0, 1, and 2 are defaulted to 9600 baud, 7-bit ASCII, Even parity and 1 stop bit, or 9600-7-E-1.
* Port 3 is defaulted to 300 baud for printers (unsure of the ASCII, parity and stop settings).
* Each port is programmable via S.XSMCB to adjust the baud rate, ASCII, parity and stop bits.
  * Available baud rates: 75, 300, 1,200, 2,400, 4,800, 9,600, 19,200
  * Available ASCII data bits: 5, 6, 7, 8
  * Available parity options: Odd, Even, No Parity
  * Available stop bits: 1, 2
* The MUX Control Byte Value can be set by following the operation below:

The desired control byte value to which UPSI is set is determined by the format which is to be used on the channel. The format is classified into four characteristics: data length, parity, number of stop bits transmitted, and baud rate. Several selections are available for each characteristic and each selection has a value associated with it. The control byte value is obtained by choosing one selection within each characteristic and adding up the values associated with the selections chosen. 

The length characteristic defines the number of "data" bits per character, exclusive of start, parity, and stop bits. Four selections are available:
| Number of Bits | Control Byte Value |
| ------------- | ------------- |
| 5 | 0 |
| 6 | 2 |
| 7 | 4 |
| 8 | 6 |

The parity characteristic defines whether a parity bit exists and if so, how it is computed. Three selections are available:
| Parity | Control Byte Value |
| ------------- | ------------- |
| Odd | 0 |
| Even | 1 |
| None | 16 |

The number of stop bits transmitted characteristic defines the number of stop bits per transmitted character. It has no effect on received data. Two selections are available:
| No. of Stop Bits | Control Byte Value |
| ------------- | ------------- |
| 1 | 0 |
| 2 | 8 |

ASCII CRT's and teletypes require one stop bit. Baudot devices require two.

The baud rate characteristic defines the rate at which data is transferred into and out of the channel. Eight selections are available:
| Baud Rate (BPS) | Control Byte Value |
| ------------- | ------------- |
| 75 | 32 |
| 300 | 64 |
| 1,200 | 96 |
| 2,400 | 128 |
| 4,800 | 160 |
| 9,600 | 192 |
| 19,200 | 224 |

The 4-port interface must be modified if it 1is to operate at 19,200 baud.

The standard channel format is 7 bits, an even parity bit, and one stop bit, at 9,600 baud. This gives a control byte value of 4+1+0+192=197. If it were desired to set channel CRT2 to this format, it could be done with the following JCL statements:
```
.SETA UPSI=197
.USE CRTO FOR SYSO
.RUN [S.]XSMCB
```

# MUX MMIO
| Device &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Address &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Usage |
| ------------- | ------------- | ------------- |
| MUX Board 0 | F200 | MUX Port 0 status/control |
| MUX Board 0 | F201 | MUX Port 0 send/receive byte|
| MUX Board 0 | F202 | MUX Port 1 status/control |
| MUX Board 0 | F203 | MUX Port 1 send/receive byte|
| MUX Board 0 | F204 | MUX Port 2 status/control |
| MUX Board 0 | F205 | MUX Port 2 send/receive byte|
| MUX Board 0 | F206 | MUX Port 3 status/control |
| MUX Board 0 | F207 | MUX Port 3 send/receive byte|
| MUX Board 0 | F208 | Used by CRT driver in relation to `TX_DONE` interrupts |
| MUX Board 0 | F20A | Interrupt level (for `RX_DONE` interrupts?) |
| MUX Board 0 | F20B | Set to 0xe0 by CRT driver during init. Might enable TX done interrupts |
| MUX Board 0 | F20C | A write of `(board << 4 \| port << 1 + 1)` appears to force a `TX_DONE` interrupt for the port |
|           | F20D | WIPL and some standalone diagnostics write the unprocessed character here. <br> Might be a debug port, or for a different type of MUX board | 
| MUX Board 0 | F20E | Interrupt level (for RX_DONE interrupts?) CRT driver sets both Interrupt level registers to 6 |
| Multiple Mux boards | F20F | Interrupt Cause. Shared by all mux boards, Only the board with an interrupt responds. <br> Returns `board << 4 \| port << 1 \| cause`. Cause is 1 for `TX_DONE` and 0 for `RX_DONE`. | 
| MUX Board 1 | F21x | Repeat of above registers for a second MUX board. <br> except for Interrupt cause, which is shared by all mux boards.  |
| MUX Board Y | F2yx | And so on. <br> There is allocated space for upto 16 MUX boards |

# Schematic
Meisaka is doing incredible work to reverse engineer the MUX board. It's stunning what's been accomplished so far, without having the actual hardware at hand!

[Meisaka's Github](https://github.com/Meisaka/CenMiniCom/tree/main/MUX)

Right click and "Save As..." or "Open Image in New Tab" to see full resolution of schematics. Visit their Github for the original files to the most up to date and highest resolution files.

Meisaka's Schematic:
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/Schematics/Meisaka_MUXSchema_v3.png)


# Notable ICs
Here is a list of notable ICs used on the MUX board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

[IM6402](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/MUX%20Boards/Datasheets/IM6402.pdf) - the UART chip, around which the board is built.