# Pin Connections
We are currently working through reverse engineering the CPU6 board as best as we can. Since it is almost impossible to check every connection, we are instead focusing on tracing as many connection visually as possible, and then the big question marks that can't be visually confirmed will be listed here for me to beep out with the multimeter as time permits. Since there are likely more than 1,000 potential connection points for each individual pin, it is incredibly important to have a general area to help me search. 

If you want to double check how the reverse engineering process is going, please check in with Sjsoftware, Meisaka or Chris Giorgi on the Discord. 

**Not Found** indicates that the connection was not found from the suggestions

| Chip.Pin | Area   | Connections |
| -------- | ------ | ----------- |
| B1.1 | F11? | |
| | | |
| A2.11 | Card edge, Five chip radius-ish | |
| A14.1 | Column A | |
| A14.2 | Column A | |
| A14.4 | Column A | |
| A14.5 | Column A | |
| A14.6 | Card edge back | |
| A14.9 | Column A | |
| A14.13 | Column A | |
| A15.11 | Column A | |
| | | |
| C7.4 | B7.2 ||
| **C8.8** | B9, B10, C7, B7, B8, A8 ||
| C11.2 | stop if found: GND or pin 1, basic gates within 2 chip radius of D10 | |
| C11.3 | C12 14, 13, 12, 11| |
| C11.4 | C12 14, 13, 12, 11| |
| C11.5 | C12 14, 13, 12, 11| |
| C11.6 | C12 14, 13, 12, 11| |
| C11.9 | stop if found: H11 pin 7, 15, 14, 13, 12, 11, 10, 9. basic gates within 2 chip radius of D10 | |
| C12.2 | stop if found: GND or pin 1, basic gates within 2 chip radius of D10 | |
| C12.3 | C11 14, 13, 12, 11 | |
| C12.4 | C11 14, 13, 12, 11 | |
| C12.5 | C11 14, 13, 12, 11 | |
| C12.6 | C11 14, 13, 12, 11 | |
| C12.15 | GND | |
| **C13.2** | D10, 2 chip radius from D12 (basic gates) | |
| **C14.1** | stop if found: K5, D6, D5, D4, E7, E6, E5, F6, J13-9, K13, H11, K11 | |
| C14.3 | stop if found: C15 output pins 11-14, UD9| |
| C14.6 | stop if found: C15 output pins 11-14, UD9| |
| C14.10 | stop if found: C15 output pins 11-14, UD9| |
| C14.11 |  C13 pin 15 | |
| C14.13 | stop if found:  C15 output pins 11-14| |
| **C14.15** | stop if found: K5, D12, D11, D10, D9, D5 |  |
| **C15.1** | stop if found: K5 pin 2, H11 outputs, K11 outputs | |
| C15.2 | stop if found: K5 pin 2, H11 outputs, K11 outputs | |
| C15.3 | stop if found: AM2901s 36-39 or C9 output pins | |
| C15.4 | stop if found: AM2901s 36-39 or C9 output pins | |
| C15.5 | stop if found:AM2901s 36-39 or C9 output pins | | 
| C15.6 | stop if found:AM2901s 36-39 or C9 output pins | |
| C15.10 | VCC | |
| | | |
| A13.13 | A13 other pins, B12, B11, D12, VCC, GND | |
| A13.12 | A13 other pins, B12, B11, D12, VCC, GND | |
| | | |
| **L9.3** | E6.9, J7.1 (2909), K7.1 (2909) ||
| **L9.10** | K6 ||
| **H13.6** | K9, L9, M9 ||
| | | |
| M13.1 | AM2901s 17-10 ||
| M13.2 | AM2901s 17-10 ||
| M13.3 | AM2901s 17-10 ||
| M13.13 | AM2901s 17-10 ||
| M13.4 | Column M ||
| M13.5 | Column M ||
| M13.6 | Column M ||
| M13.7 | Column M ||
| M13.12 | F14, A14, Column M ||
| M13.14 | Stop if found: H11.10-11, 12-15, K11.10, 11, 13, 15 ||
|||| 
| M14.12  | AM2901s pins 22-25 ||
| M14.14  | AM2901s pins 22-25 ||
| M14.16  | AM2901s pins 22-25 ||
| M14.18  | AM2901s pins 22-25 ||
| M14.7  | AM2901s pins 22-25 ||
| M14.9  | AM2901s pins 22-25 ||
||||
| D4.4 | R-Array R7 or R4 (in the K6 area) to P7 and the DIP switch ||
| D6.1 | stop if found: F6, F5, H6, H5, J6, J5, L6.4, J13-9, K13-9 ||
| D6.2 | stop if found: F6, F5, H6, H5, J6, J5, L6.4, J13-9, K13-9 ||
| D6.15 | stop if found: F6, F5, H6, H5, J6, J5, L6.4, J13-9, K13-9 ||
| D9.13 | self.12, C9 ||
| D10.3 | Multiple connections - Same chip pin 5. UC13.2 TBC ||

## Failures

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| D10.3 | K5 pin 2 or 15, H11 outputs, K11 outputs, 2 chip radius (basic gates) | Not found |
| M15.9  | AM2901s pins 22-25 | Not Found? Potential broken trace? |
| K11.11 | | Not Found, believed to be NC |

## Verified 2022-06-10

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| E8.13 | | B12.5 |
| H11.14 || D7.14 |
| H11.13 || C10.9 |
| H11.11 || D6.14 |
| H11.10 || D6.5  |
| H11.7  || C11.9, C12.9 |
| D6.15  || GND |
| D6.2   || H12.9, D6.11 |
| F11.11 || B11.2, B11.13 |
| F11.10 || A13.12 |
| F11.7  || B6.1, B5.1 |
| F11.6  || E14.1, D6.6, D6.13 |
| F11.4  || B12.9 |
| D6.3   || C10.4, F12.12 |
| J7.15  || D4.5 |
| D4.4   || A14.8 |
| A14.9  || A14.10, A15.2 |
| K11.10 || B9.20, B10.20 |
| H13.13 || K12.13 |
| K12.3  || K12.2 |
| K13.7  || L7.6 |
| K13.9  || L7.8 |
| K9.1   || B12.3 |
| K9.2   || C13.2 |
| K9.3   || D10.4 |
| K9.4   || F12.9 |
| K9.15  || D12.1 |
| K9.14  || F14.6 |
| K9.13  || B15.6 |
| K9.12  || H13.6 |
| F11.12 || M8.17, E11.13 |
| B12.8  || F13.3 |
| A12.19 || K11.7, E15.10 |

## Verified 2022-06-8

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| A2.9/10  | | A15.6 |
| A2.11  | | Card Edge Front P11 |
| A3.12  | | H12.2 |
| A14.11  | | Card Edge Front P29 |
| H11.4  | | GND |
| H11.5  | | GND |
| H11.6  | | VCC |
| H12.5/11  | | L13.4/L11.9 |
| L11.2 | | P7.3 |
| L11.6  | | M10.13/L10.5 |
| L11.7  | | C10.1 |
| L11.15 | | GND |
| L14.4 | | L14.5 |


## Verified 2022-05-12

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| M14.3  | AM2901s pins 22-25 | P3.1 |
| M14.5  | AM2901s pins 22-25 | P3.2 |
| M5.2 | Column J and K (J10-13, K9, K13) | J8.7(2909), J10.10, K13.2 |
| M5.5 | Column J and K (J10-13, K9, K13) | J8.9(2909), J10.11, K13.14 |
| M5.6 | Column J and K (J10-13, K9, K13) | L8.9(2909), K9.9, J11.7 |
| M5.9 | Column J and K (J10-13, K9, K13) | L8.7(2909), J11.11 |
| M5.12 | Column J and K (J10-13, K9, K13) | J8.13(2909), J11.10, J13.14 |
| M5.15 | Column J and K (J10-13, K9, K13) | J8.11(2909), J10.7, J13.2 |
| M5.16 | Column J and K (J10-13, K9, K13) | L8.11(2909), K9.10, J12.2 |
| M5.19 | Column J and K (J10-13, K9, K13) | L8.13(2909), K9.11, J12.14 |
| M15.12  | AM2901s pins 22-25 | P3.7 |
| M15.14  | AM2901s pins 22-25 | P3.6 |
| M15.16  | AM2901s pins 22-25 | P3.5 |
| M15.18  | AM2901s pins 22-25 | P3.3 |
| M15.3  | AM2901s pins 22-25 | P3.10 |
| M15.5  | AM2901s pins 22-25 | P3.11 |
| M15.7  | AM2901s pins 22-25 | P3.12 |
| D10.2 | K5 pin 2 or 15, H11 outputs, K11 outputs, 2 chip radius (basic gates) | K5.15 |

## Verified 2022-05-11

| Chip.Pin | Area | Connections |
| -------- | ------ | ----------- |
| A1.2 | possibly ground or +5V | GND |
| A1.8 | B11, B12, C11, C12, B15, C14, A15, A14, A13 | B11.4 |
| A1.12 | possibly ground or +5V | GND |
||||
| B1.7 | B6.7 | B6.7 |
| B1.10 | Possibly ground or +5V | GND |
| B1.12 | B3, A4 | B3.5 |
| B1.13 | B3, A4 | B3.11 |
| B1.14 | B3, A4 | B3.14 |
| B2.2 | C2.2, B5.2, C5.2, D6 | C2.2, B5.2, C5.2, D6.9 |
| B2.9 | C2.9, E7, E6, E5, Rows 11,12,13,14, Row 15 A-E | C2.9, K11.9 |
| B2.10 | ground (check pin with 8) | GND |
||||
| D4.14   | D4.4 AND (H11.10-11, 12-15, K11.10, 11, 13, 15) | D4.4, E7.6 |
| D4.5    | F11.15? M13.15? | F11.15 |
| D5.10 | Should be M6.19? (beeped as pin 18) | M6.1, M6.19 |
||||
| K11.1 | E5/J5/2901 | E5.15, K12.9 |
| K11.2 | E5/J5/2901 | J5.19, K12.8 |
| K11.3 | E5/J5/2901 | J5.16, H13.12 |
