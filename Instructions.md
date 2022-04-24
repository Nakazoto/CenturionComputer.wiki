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
| 40 | 0100 0000 | ADD | _L/H, _L/H | Add bytes of two explicit registers (left plus right stored in left) |
| 41 | 0100 0001 | SUB | _L/H, _L/H | Subtract bytes of two explicit registers (left minus right stored in left) |
| 42 | 0100 0010 | AND | _L/H, _L/H | AND bytes of two explicit registers (left AND right stored in left) |
| 43 | 0100 0011 | OR | _L/H, _L/H | OR bytes of two explicit registers (left OR right stored in left) |
| 44 | 0100 0100 | XOR | _L/H, _L/H | XOR bytes of two explicit registers (left XOR right stored in left) |
| 45 | 0100 0101 | MOV | _L/H, _L/H | Copy byte of one explicit register into other explicit register (right into left) |
| 46 | 0100 0110 | ?? | | |
| 47 | 0100 0111 | ?? | | Execute micro code? |
| 48 | 0100 1000 | ADD | BL, AL | Add bytes of implicit AL and BL (AL plus BL stored in BL) |
| 49 | 0100 1001 | SUB | BL, AL | Subtract bytes of implicit AL and BL (AL minus BL stored in BL) |
| 4A | 0100 1010 | AND | BL, AL | AND bytes of implicit AL and BL (AL AND BL stored in BL) |
| 4B | 0100 1011 | OR | BL, AL | OR bytes of implicit AL and BL (AL OR BL stored in BL)|
| 4C | 0100 1100 | XOR | BL, AL | XOR bytes of two implicit registers (AL XOR BL stored in BL) |
| 4D | 0100 1101 | MOV | BL, AL | Copy byte of one implicit register into other explicit register (AL into BL) |
| 4E | 0100 1110 | ?? | | |
| 4F | 0100 1111 | ?? | | |
| | | | | |
| 50 | 0101 0000 | ADD | _X, _X | Add two explicit registers (left plus right stored in left) |
| 51 | 0101 0001 | SUB | _X, _X | Subtract two explicit registers (left minus right stored in left) |
| 52 | 0101 0010 | AND | _X, _X | AND two explicit registers (left AND right stored in left) |
| 53 | 0101 0011 | OR | _X, _X | OR two explicit registers (left OR right stored in left) |
| 54 | 0101 0100 | XOR | _X, _X | XOR two explicit registers (left XOR right stored in left) |
| 55 | 0101 0101 | MOV | _X, _X | Copy one explicit register into other explicit register (right into left) |
| 56 | 0101 0110 | ?? | | |
| 57 | 0101 0111 | ?? | | |
| 58 | 0101 1000 | ADD | BX, AX | Add implicit AX and BX (AX plus BX stored in BX) |
| 59 | 0101 1001 | SUB | BX, AX | Subtract implicit AX and BX (AX minus BX stored in BX) |
| 5A | 0101 1010 | AND | BX, AX | AND implicit AX and BX (AX AND BX stored in BX) |
| 5B | 0101 1011 | OR | BX, AX | OR implicit AX and BX (AX OR BX stored in BX) |
| 5C | 0101 1100 | MOV | DX, AX | Copy byte of one implicit register into other explicit register (AX into DX) |
| 5D | 0101 1101 | MOV | BX, AX | Copy byte of one implicit register into other explicit register (AX into BX) |
| 5E | 0101 1110 | MOV | EX, AX | Copy byte of one implicit register into other explicit register (AX into EX) |
| 5F | 0101 1111 | MOV | SP, AX | Copy byte of one implicit register into other explicit register (AX into SP) |
| | | | | |
| 60 | 0110 0000 | LD | CX, #Imm. | Load immediate address into full word CX |
| 61 | 0110 0001 | LD | CX, Addr. | Load direct address into full word CX |
| 62 | 0110 0010 | LD | CX, [Addr.] | Load indirect address into full word CX |
| 63 | 0110 0011 | LD | CX, PC+N | Load direct Program Counter offset by N address into full word CX |
| 64 | 0110 0100 | LD | CX, [PC+N] | Load indirect Program Counter offset by N address into full word CX |
| 65 | 0110 0101 | LD | CX, _[R]_ | Load indexed mode register into full word CX |
| 66 | 0110 0110 | ?? | | |
| 67 | 0110 0111 | ?? | | |
| 68 | 0110 1000 | ST | CX, #Imm. | Store full word of CX into immediate address |
| 69 | 0110 1001 | ST | CX, Addr. | Store full word of CX into direct address |
| 6A | 0110 1010 | ST | CX, [Addr.] | Store full word of CX into indirect address |
| 6B | 0110 1011 | ST | CX, PC+N | Store full word of CX into direct Program Counter offset by N address |
| 6C | 0110 1100 | ST | CX, [PC+N] | Store full word of CX into indirect Program Counter offset by N address |
| 6D | 0110 1101 | ST | CX, _[R]_ | Store full word of CX into indexed mode register |
| 6E | 0110 1110 | ?? | | |
| 6F | 0110 1111 | ?? | | |
| | | | | |
| 70 | 0111 0000 | JUMP | #D | Jump to immediate address|
| 71 | 0111 0001 | JUMP | A | Jump to direct address |
| 72 | 0111 0010 | JUMP | [A] | Jump to indirect address |
| 73 | 0111 0011 | JUMP | PC+N | Jump to direct Program Counter offset by N address |
| 74 | 0111 0100 | JUMP | [PC+N] | Jump to indirect Program Counter offset by N address |
| 75 | 0111 0101 | JUMP | _[R]_ | Jump to indexed mode register |
| 76 | 0111 0110 | SYSCALL | | Call interrupt level 15 |
| 77 | 0111 0111 | ?? | | |
| 78 | 0111 1000 | CALL | #D | Call immediate address |
| 79 | 0111 1001 | CALL | A | Call direct address |
| 7A | 0111 1010 | CALL | [A] | Call indirect address |
| 7B | 0111 1011 | CALL | PC+N | Call direct Program Counter offset by N address |
| 7C | 0111 1100 | CALL | [PC+N] | Call indirect Program Counter offset by N address |
| 7D | 0111 1101 | CALL | _[R]_ | Call indexed mode register |
| 7E | 0111 1110 | ?? | | Memory banking? |
| 7F | 0111 1111 | ?? | | Memory banking? |
| | | | | |
| 80 | 1000 0000 | LD | AL, #Imm. | Load immediate address into byte of AL register |
| 81 | 1000 0001 | LD | AL, Addr. | Load direct address into byte of AL register |
| 82 | 1000 0010 | LD | AL, [Addr.] | Load indirect address into byte of AL register |
| 83 | 1000 0011 | LD | AL, PC+N | Load direct Program Counter offset by N address into byte of AL register |
| 84 | 1000 0100 | LD | AL, [PC+N] | Load indirect Program Counter offset by N address into byte of AL register |
| 85 | 1000 0101 | LD | AL, _[R]_ | Load indexed register into byte of AL register |
| 86 | 1000 0110 | ?? | | |
| 87 | 1000 0111 | ?? | | |
| 88 | 1000 1000 | LD | AL, [AX] | Load byte from memory address stored in AX into AL register |
| 89 | 1000 1001 | LD | AL, [BX] | Load byte from memory address stored in BX into AL register |
| 8A | 1000 1010 | LD | AL, [RT] | Load byte from memory address stored in RT into AL register |
| 8B | 1000 1011 | LD | AL, [DX] | Load byte from memory address stored in DX into AL register |
| 8C | 1000 1100 | LD | AL, [EX] | Load byte from memory address stored in EX into AL register |
| 8D | 1000 1101 | LD | AL, [SP] | Load byte from memory address stored in SP into AL register |
| 8E | 1000 1110 | ?? | | |
| 8F | 1000 1111 | ?? | | |
| | | | | |
| 90 | 1001 0000 | LD | AX, #Imm. | Load immediate address into full word of AX register |
| 91 | 1001 0001 | LD | AX, Addr. | Load direct address into full word of AX register |
| 92 | 1001 0010 | LD | AX, [Addr.] | Load indirect address into full word of AX register |
| 93 | 1001 0011 | LD | AX, PC+N | Load direct Program Counter offset by N address into full word of AX register |
| 94 | 1001 0100 | LD | AX, [PC+N] | Load indirect Program Counter offset by N address into full word of AX register |
| 95 | 1001 0101 | LD | AX, _[R]_ | Load indexed register into full word of AX register |
| 96 | 1001 0110 | ?? | | |
| 97 | 1001 0111 | ?? | | |
| 98 | 1001 1000 | LD | AX, [AX] | Load word from memory address stored in AX into AX register |
| 99 | 1001 1001 | LD | AX, [BX] | Load word from memory address stored in BX into AX register |
| 9A | 1001 1010 | LD | AX, [RT] | Load word from memory address stored in RT into AX register |
| 9B | 1001 1011 | LD | AX, [DX] | Load word from memory address stored in DX into AX register |
| 9C | 1001 1100 | LD | AX, [EX] | Load word from memory address stored in EX into AX register |
| 9D | 1001 1101 | LD | AX, [SP] | Load word from memory address stored in SP into AX register |
| 9E | 1001 1110 | ?? | | |
| 9F | 1001 1111 | ?? | | |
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