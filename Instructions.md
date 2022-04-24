# Instructions
This is a list of the available registers, OpCodes / Instructions, and what they mean.

# Registers
| Full Word | High Byte | Low Byte | Notes |
| ------------- | ------------- | ------------- | ------------- |
| AX | AH | AL |
| BX | BH | BL |
| RT | RH | RL | Return Register |
| DX | BH | BL |
| EX | EH | AL |
| SP |  |  | Stack Pointer |
| PC |  |  | Program Counter |
| Extra? | | | Don't use? |

# Instructions
| Hex | Binary | Code | Address | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 00 | 0000 0000 | HLT | | Halts the CPU |
| 01 | 0000 0001 | NOP | | No Operation |
| 02 | 0000 0010 | FSN | | Set the Sign Flag |
| 03 | 0000 0011 | FCN | | Clear the Sign Flag |
| 04 | 0000 0100 | FSI | | Set the Interrupt Flag |
| 05 | 0000 0101 | FCI | | Clear the Interrupt Flag |
| 06 | 0000 0110 | FSC | | Set the Carry Flag |
| 07 | 0000 0111 | FCC | | Clear the Carry Flag |
| 08 | 0000 1000 | FCA | | Clear all Flags |
| 09 | 0000 1001 | RET | | Return from Function |
| 0A | 0000 1010 | RETI | | Return from Interrupt |
| 0B | 0000 1011 | ?? | |  |
| 0C | 0000 1100 | ?? | |  |
| 0D | 0000 1101 | ?? | |  |
| 0E | 0000 1110 | DLY | | Delay 4.5 ms |
| 0F | 0000 1111 | ?? | |  |
| | | | | |
| 10 | 0001 0000 | BCS | PC+N | Branch if Carry Set |
| 11 | 0001 0001 | BCC | PC+N | Branch if Carry Clear |
| 12 | 0001 0010 | BNS | PC+N | Branch if Negative Set |
| 13 | 0001 0011 | BNC | PC+N | Branch if Negative Clear |
| 14 | 0001 0100 | BZS | PC+N | Branch if Zero Set (Branch if Equal) |
| 15 | 0001 0101 | BZC | PC+N | Branch if Zero Clear (Branch if Not Equal) |
| 16 | 0001 0110 | BLT | PC+N | Branch if Less Than |
| 17 | 0001 0111 | BGE | PC+N | Branch if Greater Than or Equal |
| 18 | 0001 1000 | BGT | PC+N | Branch if Greater Than |
| 19 | 0001 1001 | BLE | PC+N | Branch if Less Than or Equal |
| 1A | 0001 1010 | BS1 | PC+N | Branch if Sense Switch 1 Set |
| 1B | 0001 1011 | BS2 | PC+N | Branch if Sense Switch 2 Set |
| 1C | 0001 1100 | BS3 | PC+N | Branch if Sense Switch 3 Set |
| 1D | 0001 1101 | BS4 | PC+N | Branch if Sense Switch 4 Set |
| 1E | 0001 1110 | ?? |  |  |
| 1F | 0001 1111 | ?? |  |  |
| | | | | |
| 20 | 0010 0000 | INC | _L/H | Increment byte of explicit register |
| 21 | 0010 0001 | DEC | _L/H | Decrement byte of explicit register |
| 22 | 0010 0010 | CLR | _L/H | Clear byte of explicit register (22 32 = CPU ID) |
| 23 | 0010 0011 | NOT | _L/H | Invert byte of explicit register |
| 24 | 0010 0100 | LSL | _L/H | Shift byte of explicit register left |
| 25 | 0010 0101 | LSR | _L/H | Shift byte of explicit register right |
| 26 | 0010 0110 | RRC | _L/H | Rotate byte of explicit register right (wraps through carry) |
| 27 | 0010 0111 | RLC | _L/H | Rotate byte of explicit register left (wraps through carry) |
| 28 | 0010 1000 | INC | AL | Increment byte of implicit AL register |
| 29 | 0010 1001 | DEC | AL | Decrement byte of implicit AL register |
| 2A | 0010 1010 | CLR | AL | Clear byte of implicit AL register |
| 2B | 0010 1011 | NOT | AL | Invert byte of implicit AL register |
| 2C | 0010 1100 | LSL | AL | Shift byte of implicit AL register left |
| 2D | 0010 1101 | LSR | AL | Shift byte of implicit AL register right |
| 2E | 0010 1110 | ?? |  | Memory mapping? |
| 2F | 0010 1111 | ?? |  | DMA? |
| | | | | |
| 30 | 0011 0000 | INC | _X | Increment full word of explicit register |
| 31 | 0011 0001 | DEC | _X | Decrement full word of explicit register |
| 32 | 0011 0010 | CLR | _X | Clear full word of explicit register |
| 33 | 0011 0011 | NOT | _X | Invert full word of explicit register |
| 34 | 0011 0100 | LSL | _X | Shift full word of explicit register left |
| 35 | 0011 0101 | LSR | _X | Shift full word of explicit register right |
| 36 | 0011 0110 | RRC | _X | Rotate full word of explicit register right |
| 37 | 0011 0111 | RLC | _X | Rotate full word of explicit register left |
| 38 | 0011 1000 | INC | AX | Increment full word of implicit AX register |
| 39 | 0011 1001 | DEC | AX | Decrement full word of implicit AX register |
| 3A | 0011 1010 | CLR | AX | Clear full word of implicit AX register |
| 3B | 0011 1011 | NOT | AX | Invert full word of implicit AX register |
| 3C | 0011 1100 | LSL | AX | Shift full word of implicit AX register left |
| 3D | 0011 1101 | LSR | AX | Shift full word of implicit AX register right |
| 3E | 0011 1110 | INC | RT | Increment full word of implicit RT register |
| 3F | 0011 1111 | XXX | RT | Decrement full word of implicit RT register |
| | | | | |
| 40 | 0100 0000 | XXX | XX | XXXX |
| 41 | 0100 0001 | XXX | XX | XXXX |
| 42 | 0100 0010 | XXX | XX | XXXX |
| 43 | 0100 0011 | XXX | XX | XXXX |
| 44 | 0100 0100 | XXX | XX | XXXX |
| 45 | 0100 0101 | XXX | XX | XXXX |
| 46 | 0100 0110 | XXX | XX | XXXX |
| 47 | 0100 0111 | XXX | XX | XXXX |
| 48 | 0100 1000 | XXX | XX | XXXX |
| 49 | 0100 1001 | XXX | XX | XXXX |
| 4A | 0100 1010 | XXX | XX | XXXX |
| 4B | 0100 1011 | XXX | XX | XXXX |
| 4C | 0100 1100 | XXX | XX | XXXX |
| 4D | 0100 1101 | XXX | XX | XXXX |
| 4E | 0100 1110 | XXX | XX | XXXX |
| 4F | 0100 1111 | XXX | XX | XXXX |
| | | | | |
| 50 | 0101 0000 | XXX | XX | XXXX |
| 51 | 0101 0001 | XXX | XX | XXXX |
| 52 | 0101 0010 | XXX | XX | XXXX |
| 53 | 0101 0011 | XXX | XX | XXXX |
| 54 | 0101 0100 | XXX | XX | XXXX |
| 55 | 0101 0101 | XXX | XX | XXXX |
| 56 | 0101 0110 | XXX | XX | XXXX |
| 57 | 0101 0111 | XXX | XX | XXXX |
| 58 | 0101 1000 | XXX | XX | XXXX |
| 59 | 0101 1001 | XXX | XX | XXXX |
| 5A | 0101 1010 | XXX | XX | XXXX |
| 5B | 0101 1011 | XXX | XX | XXXX |
| 5C | 0101 1100 | XXX | XX | XXXX |
| 5D | 0101 1101 | XXX | XX | XXXX |
| 5E | 0101 1110 | XXX | XX | XXXX |
| 5F | 0101 1111 | XXX | XX | XXXX |
| | | | | |
| 60 | 0110 0000 | XXX | XX | XXXX |
| 61 | 0110 0001 | XXX | XX | XXXX |
| 62 | 0110 0010 | XXX | XX | XXXX |
| 63 | 0110 0011 | XXX | XX | XXXX |
| 64 | 0110 0100 | XXX | XX | XXXX |
| 65 | 0110 0101 | XXX | XX | XXXX |
| 66 | 0110 0110 | XXX | XX | XXXX |
| 67 | 0110 0111 | XXX | XX | XXXX |
| 68 | 0110 1000 | XXX | XX | XXXX |
| 69 | 0110 1001 | XXX | XX | XXXX |
| 6A | 0110 1010 | XXX | XX | XXXX |
| 6B | 0110 1011 | XXX | XX | XXXX |
| 6C | 0110 1100 | XXX | XX | XXXX |
| 6D | 0110 1101 | XXX | XX | XXXX |
| 6E | 0110 1110 | XXX | XX | XXXX |
| 6F | 0110 1111 | XXX | XX | XXXX |
| | | | | |
| 70 | 0111 0000 | XXX | XX | XXXX |
| 71 | 0111 0001 | XXX | XX | XXXX |
| 72 | 0111 0010 | XXX | XX | XXXX |
| 73 | 0111 0011 | XXX | XX | XXXX |
| 74 | 0111 0100 | XXX | XX | XXXX |
| 75 | 0111 0101 | XXX | XX | XXXX |
| 76 | 0111 0110 | XXX | XX | XXXX |
| 77 | 0111 0111 | XXX | XX | XXXX |
| 78 | 0111 1000 | XXX | XX | XXXX |
| 79 | 0111 1001 | XXX | XX | XXXX |
| 7A | 0111 1010 | XXX | XX | XXXX |
| 7B | 0111 1011 | XXX | XX | XXXX |
| 7C | 0111 1100 | XXX | XX | XXXX |
| 7D | 0111 1101 | XXX | XX | XXXX |
| 7E | 0111 1110 | XXX | XX | XXXX |
| 7F | 0111 1111 | XXX | XX | XXXX |
| | | | | |
| 80 | 1000 0000 | XXX | XX | XXXX |
| 81 | 1000 0001 | XXX | XX | XXXX |
| 82 | 1000 0010 | XXX | XX | XXXX |
| 83 | 1000 0011 | XXX | XX | XXXX |
| 84 | 1000 0100 | XXX | XX | XXXX |
| 85 | 1000 0101 | XXX | XX | XXXX |
| 86 | 1000 0110 | XXX | XX | XXXX |
| 87 | 1000 0111 | XXX | XX | XXXX |
| 88 | 1000 1000 | XXX | XX | XXXX |
| 89 | 1000 1001 | XXX | XX | XXXX |
| 8A | 1000 1010 | XXX | XX | XXXX |
| 8B | 1000 1011 | XXX | XX | XXXX |
| 8C | 1000 1100 | XXX | XX | XXXX |
| 8D | 1000 1101 | XXX | XX | XXXX |
| 8E | 1000 1110 | XXX | XX | XXXX |
| 8F | 1000 1111 | XXX | XX | XXXX |
| | | | | |
| 90 | 1001 0000 | XXX | XX | XXXX |
| 91 | 1001 0001 | XXX | XX | XXXX |
| 92 | 1001 0010 | XXX | XX | XXXX |
| 93 | 1001 0011 | XXX | XX | XXXX |
| 94 | 1001 0100 | XXX | XX | XXXX |
| 95 | 1001 0101 | XXX | XX | XXXX |
| 96 | 1001 0110 | XXX | XX | XXXX |
| 97 | 1001 0111 | XXX | XX | XXXX |
| 98 | 1001 1000 | XXX | XX | XXXX |
| 99 | 1001 1001 | XXX | XX | XXXX |
| 9A | 1001 1010 | XXX | XX | XXXX |
| 9B | 1001 1011 | XXX | XX | XXXX |
| 9C | 1001 1100 | XXX | XX | XXXX |
| 9D | 1001 1101 | XXX | XX | XXXX |
| 9E | 1001 1110 | XXX | XX | XXXX |
| 9F | 1001 1111 | XXX | XX | XXXX |
| | | | | |
| A0 | 1010 0000 | XXX | XX | XXXX |
| A1 | 1010 0001 | XXX | XX | XXXX |
| A2 | 1010 0010 | XXX | XX | XXXX |
| A3 | 1010 0011 | XXX | XX | XXXX |
| A4 | 1010 0100 | XXX | XX | XXXX |
| A5 | 1010 0101 | XXX | XX | XXXX |
| A6 | 1010 0110 | XXX | XX | XXXX |
| A7 | 1010 0111 | XXX | XX | XXXX |
| A8 | 1010 1000 | XXX | XX | XXXX |
| A9 | 1010 1001 | XXX | XX | XXXX |
| AA | 1010 1010 | XXX | XX | XXXX |
| AB | 1010 1011 | XXX | XX | XXXX |
| AC | 1010 1100 | XXX | XX | XXXX |
| AD | 1010 1101 | XXX | XX | XXXX |
| AE | 1010 1110 | XXX | XX | XXXX |
| AF | 1010 1111 | XXX | XX | XXXX |
| | | | | |
| B0 | 1011 0000 | XXX | XX | XXXX |
| B1 | 1011 0001 | XXX | XX | XXXX |
| B2 | 1011 0010 | XXX | XX | XXXX |
| B3 | 1011 0011 | XXX | XX | XXXX |
| B4 | 1011 0100 | XXX | XX | XXXX |
| B5 | 1011 0101 | XXX | XX | XXXX |
| B6 | 1011 0110 | XXX | XX | XXXX |
| B7 | 1011 0111 | XXX | XX | XXXX |
| B8 | 1011 1000 | XXX | XX | XXXX |
| B9 | 1011 1001 | XXX | XX | XXXX |
| BA | 1011 1010 | XXX | XX | XXXX |
| BB | 1011 1011 | XXX | XX | XXXX |
| BC | 1011 1100 | XXX | XX | XXXX |
| BD | 1011 1101 | XXX | XX | XXXX |
| BE | 1011 1110 | XXX | XX | XXXX |
| BF | 1011 1111 | XXX | XX | XXXX |
| | | | | |
| C0 | 1100 0000 | XXX | XX | XXXX |
| C1 | 1100 0001 | XXX | XX | XXXX |
| C2 | 1100 0010 | XXX | XX | XXXX |
| C3 | 1100 0011 | XXX | XX | XXXX |
| C4 | 1100 0100 | XXX | XX | XXXX |
| C5 | 1100 0101 | XXX | XX | XXXX |
| C6 | 1100 0110 | XXX | XX | XXXX |
| C7 | 1100 0111 | XXX | XX | XXXX |
| C8 | 1100 1000 | XXX | XX | XXXX |
| C9 | 1100 1001 | XXX | XX | XXXX |
| CA | 1100 1010 | XXX | XX | XXXX |
| CB | 1100 1011 | XXX | XX | XXXX |
| CC | 1100 1100 | XXX | XX | XXXX |
| CD | 1100 1101 | XXX | XX | XXXX |
| CE | 1100 1110 | XXX | XX | XXXX |
| CF | 1100 1111 | XXX | XX | XXXX |
| | | | | |
| D0 | 1101 0000 | XXX | XX | XXXX |
| D1 | 1101 0001 | XXX | XX | XXXX |
| D2 | 1101 0010 | XXX | XX | XXXX |
| D3 | 1101 0011 | XXX | XX | XXXX |
| D4 | 1101 0100 | XXX | XX | XXXX |
| D5 | 1101 0101 | XXX | XX | XXXX |
| D6 | 1101 0110 | XXX | XX | XXXX |
| D7 | 1101 0111 | XXX | XX | XXXX |
| D8 | 1101 1000 | XXX | XX | XXXX |
| D9 | 1101 1001 | XXX | XX | XXXX |
| DA | 1101 1010 | XXX | XX | XXXX |
| DB | 1101 1011 | XXX | XX | XXXX |
| DC | 1101 1100 | XXX | XX | XXXX |
| DD | 1101 1101 | XXX | XX | XXXX |
| DE | 1101 1110 | XXX | XX | XXXX |
| DF | 1101 1111 | XXX | XX | XXXX |
| | | | | |
| E0 | 1110 0000 | XXX | XX | XXXX |
| E1 | 1110 0001 | XXX | XX | XXXX |
| E2 | 1110 0010 | XXX | XX | XXXX |
| E3 | 1110 0011 | XXX | XX | XXXX |
| E4 | 1110 0100 | XXX | XX | XXXX |
| E5 | 1110 0101 | XXX | XX | XXXX |
| E6 | 1110 0110 | XXX | XX | XXXX |
| E7 | 1110 0111 | XXX | XX | XXXX |
| E8 | 1110 1000 | XXX | XX | XXXX |
| E9 | 1110 1001 | XXX | XX | XXXX |
| EA | 1110 1010 | XXX | XX | XXXX |
| EB | 1110 1011 | XXX | XX | XXXX |
| EC | 1110 1100 | XXX | XX | XXXX |
| ED | 1110 1101 | XXX | XX | XXXX |
| EE | 1110 1110 | XXX | XX | XXXX |
| EF | 1110 1111 | XXX | XX | XXXX |
| | | | | |
| F0 | 1111 0000 | XXX | XX | XXXX |
| F1 | 1111 0001 | XXX | XX | XXXX |
| F2 | 1111 0010 | XXX | XX | XXXX |
| F3 | 1111 0011 | XXX | XX | XXXX |
| F4 | 1111 0100 | XXX | XX | XXXX |
| F5 | 1111 0101 | XXX | XX | XXXX |
| F6 | 1111 0110 | XXX | XX | XXXX |
| F7 | 1111 0111 | XXX | XX | XXXX |
| F8 | 1111 1000 | XXX | XX | XXXX |
| F9 | 1111 1001 | XXX | XX | XXXX |
| FA | 1111 1010 | XXX | XX | XXXX |
| FB | 1111 1011 | XXX | XX | XXXX |
| FC | 1111 1100 | XXX | XX | XXXX |
| FD | 1111 1101 | XXX | XX | XXXX |
| FE | 1111 1110 | XXX | XX | XXXX |
| FF | 1111 1111 | XXX | XX | XXXX |