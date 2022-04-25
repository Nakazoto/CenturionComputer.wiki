# Microcode

The microcode is a 56 bit horizontal microcode controlled by AM2909 and AM2911 sequencers.

## Microcode word format

Bit 55 is MSB.

| Bit   | Board Rom | PL Pins | Function                             | Comments |
|-------|-----------|---------|--------------------------------------|----------|
| 3-0   | E3        |         |  D2/D3 Decoder Input                 | Decoded before loaded into pipeline register. Possibly clocked in earlier in machine cycle |
| 6-4   | E3        |         |  E6 Decoder Input                    |          |
| 7     | E3        |         |  K11 Decoder Input bit 0?            | From E5 pin 15 to K11 pin 1 to be confirmed                         |
| 9-8   | J3        |         |  K11 Decoder Input bit 1-2?          | From J5 pins 16 and 19 to K11 pins 2 and 3 to be confirmed          |
| 12-9  | J3        |         |  H11 Decoder Input                   | Pin 3 on decoder traced. Confirm pins 1 and 2 from J5 pins 6 and 9  |
| 15-13 | J3        |         |  E7 Decoder Input                    | Pin 2 on decoder traced. Confirm pins 1 and 3 from J5 pins 15 and 2 |
| 23-16 | M3        |         |  Low 8 bits of sequencer direct input, constant input to data bus (inverted) | D2/D3 address 13 enables constant |
| 26-24 | L3        |         |  High 3 bits of sequencer direct input |        |
| 27    | L3        |         |  Sequencer stack enable (!FE)         |         |
| 28    | L3        |         |  Sequencer push or pop  (PUP)         |         |
| 30-29 | L3        |         |  Sequencer 0-3 mux select (inverted)  |         |
| 31    | L3        |         |  Sequencer 4-7 mux select S0 (inverted) | Confirm K6 pin 3 to L9 pin 10 |
| 32    | H3        |         |  Sequencer 4-7 mux select S1/1          | Confirm J6 pin 5 from K5 pin 15. Combines with bit 54          |
| 33    | H3        |         |  Case control                           | Confirm J13/K13 enable pins from H5 pin 16                     |
| 36-34 | H3        |         |  AM2901 I210 inputs                     |                                                                |
| 39-37 | H3        |         |  AM2901 I543 inputs                     | Confirm AM2901 pins 26, 28, 27 respectively from H5 pins 15, 5 and 2 |
| 42-40 | F3        |         |  AM2901 I876 inputs                     |        |
| 46-43 | F3        |         |  AM2901 B Register Select               | Confirm from F5 pins 9, 12, 15 and 5 to AM2901 pins 17-20. Note also used as input to F11 'LS259 addressable latch for CPU control. Possibly also for M13 'LS259 or some other input |
| 47    | F3        |         |  AM2901 A Register Select bit 0         | A Register Select maybe used as input to M13        |
| 50-48 | K3        |         |  AM2901 A Register Select bit 3-1       | Confirm K5 pins 19 and 6 to AM2901 pins 3 and 1 |
| 51    | K3        |         |  Shift/Carry input to AM2901 mux S0     |         |
| 52    | K3        |         |  Shift/Carry input to AM2901 mux S1     | Confirm K5 pin 12 to F6 pin 2 |
| 53    | K3        |         |  Unknown.                               | Possibly select for flow control, maybe 'LS153 at J12 |
| 54    | K3        |         |  Sequencer 4-7 mux select S1/2          | Combines with bit 32 |
| 55    | K3        |         |  Unknown.                               | Possibly select for flow control, maybe 'LS153 at J12 |