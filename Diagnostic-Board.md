# Diagnostic Board

The diagnostic board is a custom board built by Centurion technicians to make troubleshooting systems on site easier. It was designed to be compatible with CPU5 and CPU6 systems, as well as be capable of being expanded for future CPU7+ systems. However, the company went bankrupt before any further revisions could me made. As such, only one revision exists. The board documented here is serial number P02.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Diag%20Board/DIAG_F.jpg)

# Diagnostic Tests
The Diagnostic Board features up to 16 tests, though we have only been able to confirm operation of 13 of these. The Diagnostic board features two hexadecimal LED displays to display the current test selected, error codes, or indicate a pass/fail condition. The four decimal points on the hexadecimal displays give information about the test.

* Bottom Right only: Test running

* Bottom Left and Bottom Right: Test passed

* Top Right and Bottom Right: Test failed

**Tests**

| Test # | Test | Notes |
| ------------- | ------------- | ------------- |
| 00 | Blank | |
| 01 | DMA Register Read/Write Test | |
| 02 | Basic Memory Test | Writes corresponding address value to memory location |
| 03 | DMA Related Test? | |
| 04 | MUX Transmit Test | Continuously write U on terminal |
| 05 | MUX Receive Test | Echoes back whatever is typed and shows parity errors on hexadecimal display |
| 06 | MUX Receive Interrupt Test | Same as Test 05 but utilizes daisy chain interrupt, card must be placed next to CPU card |
| 07 | Hawk Drive Test | |
| 08 | Hawk Drive Test | |
| 09 | Hawk Drive Test | |
| 0A | TOS - Test Operating System | See below for more details |
| 0B | Copy of Bootstrap ROM | Only includes support for Hawk and Finch drives |
| 0C | DIAG Board Self Test | 1C if checksum fails, 2C if RAM fails, all LEDs on if passes |
| 0D | Auxiliary Tests | See below for more details |
| 0E | Blank? | |
| 0F | Blank? | |

# Test 0D - Auxiliary Tests
These are higher level tests that are displayed in a Menu on the data terminal and selected/run using the keyboard.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Diag%20Board/Photos/AUX_Tests.jpg)





# Schematic

This schematic was reverse engineered by tracing out each individual line on the board itself. We are fairly confident it is mostly correct, but there could be errors still present.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Diag%20Board/Schematics/DIAG_Card_Schematic_v1.5.png)


# Notable ICs

Here is a list of notable ICs used on the diagnostic board with links to their datasheets. Standard 7400 series logic chips are not included in this list.

MM2716 - 16,384 bit (2,048 x 8) UV Eraseable PROM - [Datasheet](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer/Diag%20Board/Datasheets/MM2716.pdf)
