# Instructions
This is a list of the available registers, OpCodes / Instructions, and what they mean. These were all reverse engineered by just looking at existing code and recognizing patterns. As such, this list may be incomplete or full of errors. Any resemblance to the mnemonics or syntax used by other processors, such as the 8086, is simply because we borrowed existing syntax where it seemed fit. The processor itself shares no design or architecture with any other documented existing processors we're aware of. It is based upon the CPU4 and CPU5 earlier Warrex designs, and apparently the CD 200 before that, but we have no documentation for those either.

# Registers
| Name | Full Word | High Byte | Low Byte | Usage | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| A | AW | AH | AL | Primary Accumulator | Primary register, commonly used in implicit operations, can use full addressing modes |
| B | BW | BH | BL | Secondary Accumulator | Primary register, commonly used in implicit operations, can use full addressing modes |
| X | XW |  |  | Primary Index | Can only do word operations (Not true for CPU6?) |
| Y | YW | YH | YL | Secondary Index or Working Register | Index registers or working storage registers |
| Z | ZW | ZH | ZL | Secondary Index or Working Register | Index registers or working storage registers |
| S | SW | SH | SL | Stack Register | Global among all interrupt levels and used to maintain stack during subroutine exits and entries |
| C |  |  |  | Context Register | Contains the status condition indicators (fault, link, minus, and value) and preceding interrupt level |
| P |  |  |  | Program Counter Base | Contains initial program counter value to be used when starting up or returning from interrupt |

# Contexts

Each register and the flags appears to exist in 16 contexts and these contexts are mapped between 0x0000 and 0x00FF 16 bytes per context starting with context 0 and working upwards. The registers are stored in the memory in the order given above. Writing to the memory of another context updates the registers for that context. Writing to the memory for your own context appears to change the register value except for PC and the unknown extra register. Possibly PC is cached/reloaded on a context switch.

The processor starts in context 0. Context 15 is used by what appears to be a syscall instruction, context 6 is used by the MUX interrupt test, context 1 is used programatically during MMU testing.

Interrupts (or at least the one sample we have) are processed by a hardware triggered context switch, the execution of code in the new context, and then an 0x0A instruction.

# Instruction Organization
Instructions are constructed a nibble at a time, like a Build a Bear. The high nibble of the high byte determines what kind of operation is being executed. It should be noted that the lowest bit of the high nibble determines whether we are doing a byte operation or a word operation (excluding Control, Branch, X register and Jump operations). For example, 0x8 is 1000 in binary and is a byte operation. 0x9 is 1001 in binary and is a word operation. Both operation load the A register, but the low bit being either "0" or "1" is what determines whether we are loading a byte or word.

| High nibble | Operation type|
| ------------- | ------------- |
| 0x0 | Control instructions |
| 0x1 | Conditional branch instructions |
| 0x2 | Single Register byte operations |
| 0x3 | Single register word operations |
| 0x4 | Double register byte operations |
| 0x5 | Double register word operations |
| 0x6 | X register memory reference operations |
| 0x7 | Jump operations |
| 0x8 | A register load byte operations |
| 0x9 | A register load word operations |
| 0xA | A register store byte operations |
| 0xB | A register store word operations |
| 0xC | B register load byte operations |
| 0xD | B register load word operations |
| 0xE | B register store byte operations |
| 0xF | B register store word operations |

# Addressing Modes
Instructions can be either 1-byte, 2-byte or 3-byte depending on the type of instruction. The second or third byte (if present) are related to addressing, or directing the instruction as to which location in memory to act upon. Addressing can be either implicit or explicit. Implicit means that no addressing is specified, and that specific instruction operates on only one specific location. Explicit means the programmer must state which location they will perform the operation on.

In the chart below, the addressing mode and what is expected at each nibble of each operation is shown.

HB = High Byte; MB = Mid Byte; LB = Low Byte

HN = High Nibble; LN = Low Nibble

| HB_HN &nbsp; &nbsp; &nbsp; | HB_LN &nbsp; &nbsp; &nbsp; | MB_HN &nbsp; | MB_LN &nbsp; | LB_HN &nbsp; | LB_LN &nbsp; | Note |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 0 | Op (0-F) |  |  |  |  | Control Operations |
||||||||
| 1 | Op (0-F) | Displace | Displace |  |  | Branch Operations |
||||||||
| 2 | Op (0-7) | Source Reg. |  |  |  | Single Register Explicit Byte Operation |
| 2 | Op (8-F) |  |  |  |  | Single Register Implicit Byte Operation |
| 3 | Op (0-7) | Source Reg. |  |  |  | Single Register Explicit Word Operation |
| 3 | Op (8-F) |  |  |  |  | Single Register Implicit Word Operation |
||||||||
| 4 | Op (0-7) | Source Reg. | Dest. Reg. |  |  | Double Register Explicit Byte Operation |
| 4 | Op (8-F) |  |  |  |  | Double Register Implicit Byte Operation |
| 5 | Op (0-7) | Source Reg. | Dest. Reg. |  |  | Double Register Explicit Word Operation |
| 5 | Op (8-F) |  |  |  |  | Double Register Implicit Word Operation |
||||||||
| Op (6-F) | 0 | Literal | Literal |  |  | Literal Memory Address Byte Operation |
| Op (6-F) | 0 | Literal | Literal | Literal | Literal | Literal Memory Address Word Operation |
| Op (6-F) | 1 | Direct | Direct | Direct | Direct | Direct Memory Address Operation |
| Op (6-F) | 2 | Indirect | Indirect | Indirect | Indirect | Indirect Memory Address Operation |
| Op (6-F) | 3 | Displace | Displace |  |  | Relative to Current Location Memory Address Operation |
| Op (6-F) | 4 | Displace | Displace |  |  | Indirect Relative to Current Location Memory Address Operation |
| Op (6-F) | 5 | Register | Modifier | Displace | Displace | Indexed Addressing (Modifier Table Below) |
| Op (6-F) | 8-F |  |  |  |   | Implicit Indexing (8 - F => A - P Reg.) |

| Modifier | Note |
| ------------- | ------------- |
| 0 | Index |
| 1 | Index; Index returned, incremented by ^ |
| 2 | Decrement and Index |
|  |  |
| 4 | Index indirect |
| 5 | Index indirect; Index returned, incremented by ^ |
| 6 | Decrement and index indirect |
|  |  |
| 8 | Index with displacement |
| 9 | Index with displacement; Index returned, incremented by ^ |
| A | Decrement and index with displacement |
|  |  |
| C | Index with displacement indirect |
| D | Index with displacement indirect, Index returned, incremented by ^ |
| E | Decrement and index with displacement indirect |

# Full Instruction List
This is a full list of instructions in order of hexadecimal value. Depending on the operation, this may not be the most effective way of looking up an instruction but is included for completeness.

Note: Despite saying "completeness" in the previous sentence, this list is very much so incomplete and a constant work in progress. If something seems incredibly strange or broken, it most likely is.

| Hex | Binary | Code | Address Byte | Address Byte | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 00 | 0000 0000 | HLT | | | Halts the CPU |
| 01 | 0000 0001 | NOP | | | No Operation |
| 02 | 0000 0010 | SF | | | Set Fault |
| 03 | 0000 0011 | RF | | | Reset Fault |
| 04 | 0000 0100 | EI | | | Enable the Interrupt System |
| 05 | 0000 0101 | DI | | | Disable the Interrupt System |
| 06 | 0000 0110 | SL | | | Set the Link/carry Flag |
| 07 | 0000 0111 | RL | | | Reset the Link/carry Flag |
| 08 | 0000 1000 | CL | | | Complement Link |
| 09 | 0000 1001 | RSR | | | Return from subroutine |
| 0A | 0000 1010 | RI | | | Return from interrupt |
| 0B | 0000 1011 | RIM| | | Return from Interrupt Modified |
| 0C | 0000 1100 | ELO | | | Enable Link Out |
| 0D | 0000 1101 | PCX | | | Transfer PC to X |
| 0E | 0000 1110 | DLY | | | Delay 4.5 ms |
| 0F | 0000 1111 | ?? | | |  Return from Syscall or similar (pops a byte, then the new value of rt, then a byte, then the new ipl)|
| | | | | | |
| 10 | 0001 0000 | BL | PC+N | | Branch if Link/Carry Set |
| 11 | 0001 0001 | BNL | PC+N | | Branch if Link/Carry not Set|
| 12 | 0001 0010 | BF | PC+N | | Branch if Fault Set |
| 13 | 0001 0011 | BNF | PC+N | | Branch if Fault not Set |
| 14 | 0001 0100 | BZ | PC+N | | Branch if Equal to 0 |
| 15 | 0001 0101 | BNZ | PC+N | | Branch if Not Equal to 0 |
| 16 | 0001 0110 | BM | PC+N | | Branch if Minus set |
| 17 | 0001 0111 | BP | PC+N | | Branch on Positive |
| 18 | 0001 1000 | BGZ | PC+N | | Branch if Greater Than 0 |
| 19 | 0001 1001 | BLE | PC+N | | Branch if Less Than or Equal to 0 |
| 1A | 0001 1010 | BS1 | PC+N | | Branch if Sense Switch 1 Set |
| 1B | 0001 1011 | BS2 | PC+N | | Branch if Sense Switch 2 Set |
| 1C | 0001 1100 | BS3 | PC+N | | Branch if Sense Switch 3 Set |
| 1D | 0001 1101 | BS4 | PC+N | | Branch if Sense Switch 4 Set |
| 1E | 0001 1110 | BTM? | | | Branch on TTY Mark (Changed for CPU6?) |
| 1F | 0001 1111 | BEP? | | | Branch on Even Parity (Changed for CPU6?) |
| | | | | | |
| 20 | 0010 0000 | INR | _H/L | | Increment byte of explicit register |
| 21 | 0010 0001 | DCR | _H/L | | Decrement byte of explicit register |
| 22 | 0010 0010 | CLR | _H/L | | Clear byte of explicit register (22 32 = CPU ID) |
| 23 | 0010 0011 | IVR | _H/L | | Invert byte of explicit register |
| 24 | 0010 0100 | SRR | _H/L | | Shift byte of explicit register right |
| 25 | 0010 0101 | SLR | _H/L | | Shift byte of explicit register left |
| 26 | 0010 0110 | RRR | _H/L | | Rotate byte of explicit register right (wraps through carry) |
| 27 | 0010 0111 | RLR | _H/L | | Rotate byte of explicit register left (wraps through carry) |
| 28 | 0010 1000 | INAL | | | Increment byte of implicit AL register |
| 29 | 0010 1001 | DCAL | | | Decrement byte of implicit AL register |
| 2A | 0010 1010 | CLAL | | | Clear byte of implicit AL register |
| 2B | 0010 1011 | IVAL | | | Invert byte of implicit AL register |
| 2C | 0010 1100 | SRAL | | | Shift byte of implicit AL register left |
| 2D | 0010 1101 | SLAL | | | Shift byte of implicit AL register right |
| 2E | 0010 1110 | ?? | | | Memory mapping? |
| 2F | 0010 1111 | ?? | | | DMA? |
| | | | | | |
| 30 | 0011 0000 | INR | _W | | Increment word of explicit register |
| 31 | 0011 0001 | DCR | _W | | Decrement word of explicit register |
| 32 | 0011 0010 | CLR | _W | | Clear word of explicit register (22 32 = CPU ID) |
| 33 | 0011 0011 | IVR | _W | | Invert word of explicit register |
| 34 | 0011 0100 | SRR | _W | | Shift word of explicit register right |
| 35 | 0011 0101 | SLR | _W | | Shift word of explicit register left |
| 36 | 0011 0110 | RRR | _W | | Rotate word of explicit register right (wraps through carry) |
| 37 | 0011 0111 | RLR | _W | | Rotate word of explicit register left (wraps through carry) |
| 38 | 0011 1000 | INAW | | | Increment word of implicit AW register |
| 39 | 0011 1001 | DCAW | | | Decrement word of implicit AW register |
| 3A | 0011 1010 | CLAW | | | Clear word of implicit AW register |
| 3B | 0011 1011 | IVAW | | | Invert word of implicit AW register |
| 3C | 0011 1100 | SRAW | | | Shift word of implicit AW register left |
| 3D | 0011 1101 | SLAW | | | Shift word of implicit AW register right |
| 3E | 0011 1110 | INX | | | Increment word of implicit X register |
| 3F | 0011 1111 | DCX | | | Decrement word of implicit X register |
| | | | | | |
| 40 | 0100 0000 | ADD | _H/L | _H/L | Add bytes of two explicit registers (left plus right stored in left) |
| 41 | 0100 0001 | SUB | _H/L | _H/L | Subtract bytes of two explicit registers (left minus right stored in left) |
| 42 | 0100 0010 | AND | _H/L | _H/L | AND bytes of two explicit registers (left AND right stored in left) |
| 43 | 0100 0011 | ORI | _H/L | _H/L | OR bytes of two explicit registers (left OR right stored in left) |
| 44 | 0100 0100 | ORE | _H/L | _H/L | XOR bytes of two explicit registers (left XOR right stored in left) |
| 45 | 0100 0101 | XFR | _H/L | _H/L | Copy byte of one explicit register into other explicit register (right into left) |
| 46 | 0100 0110 | ?? | | | |
| 47 | 0100 0111 | ?? | | | Execute micro code? |
| 48 | 0100 1000 | AABL | | | Add bytes of implicit AL and BL (AL plus BL stored in BL) |
| 49 | 0100 1001 | SABL | | | Subtract bytes of implicit AL and BL (AL minus BL stored in BL) |
| 4A | 0100 1010 | NABL | | | AND bytes of implicit AL and BL (AL AND BL stored in BL) |
| 4B | 0100 1011 | XAXL | | | Transfer byte of implicit AL into XL |
| 4C | 0100 1100 | XAYL | | | Transfer byte of implicit AL into YL |
| 4D | 0100 1101 | XABL | | | Transfer byte of implicit AL into BL |
| 4E | 0100 1110 | XAZL | | | Transfer byte of implicit AL into ZL |
| 4F | 0100 1111 | XASL | | | Transfer byte of implicit AL into SL |
| | | | | | |
| 50 | 0101 0000 | ADD | _W | _W | Add word of two explicit registers (left plus right stored in left) |
| 51 | 0101 0001 | SUB | _W | _W | Subtract word of two explicit registers (left minus right stored in left) |
| 52 | 0101 0010 | AND | _W | _W | AND word of two explicit registers (left AND right stored in left) |
| 53 | 0101 0011 | ORI | _W | _W | OR word of two explicit registers (left OR right stored in left) |
| 54 | 0101 0100 | ORE | _W | _W | XOR word of two explicit registers (left XOR right stored in left) |
| 55 | 0101 0101 | XFR | _W | _W | Copy word of one explicit register into other explicit register (right into left) |
| 56 | 0101 0110 | ?? | | | |
| 57 | 0101 0111 | ?? | | | Execute micro code? |
| 58 | 0101 1000 | AABW | | | Add word of implicit AL and BL (AL plus BL stored in BL) |
| 59 | 0101 1001 | SABW | | | Subtract word of implicit AL and BL (AL minus BL stored in BL) |
| 5A | 0101 1010 | NABW | | | AND word of implicit AL and BL (AL AND BL stored in BL) |
| 5B | 0101 1011 | XAXW | | | Transfer word of implicit AL into XL |
| 5C | 0101 1100 | XAYW | | | Transfer word of implicit AL into YL |
| 5D | 0101 1101 | XABW | | | Transfer word of implicit AL into BL |
| 5E | 0101 1110 | XAZW | | | Transfer word of implicit AL into ZL |
| 5F | 0101 1111 | XASW | | | Transfer word of implicit AL into SL |
| | | | | | |
| 60 | 0110 0000 | LDXW | #Literal | #Literal | Load immediate address into full word RT |
| 61 | 0110 0001 | LDXW | Direct | Direct | Load direct address into full word RT |
| 62 | 0110 0010 | LDXW | [Indirect] | [Indirect] | Load indirect address into full word RT |
| 63 | 0110 0011 | LDXW | PC+N | | Load direct Program Counter offset by N address into full word RT |
| 64 | 0110 0100 | LDXW | [PC+N] | | Load indirect Program Counter offset by N address into full word RT |
| 65 | 0110 0101 | LDXW | _W, Mod. | Offset | Load indexed mode register into full word RT |
| 66 | 0110 0110 | ?? | | | |
| 67 | 0110 0111 | ?? | | | |
| 68 | 0110 1000 | STXW | ?? | | |
| 69 | 0110 1001 | STXW | ?? | | Store full word of RT into direct address |
| 6A | 0110 1010 | STXW | ?? | | Store full word of RT into indirect address |
| 6B | 0110 1011 | STXW | ?? | | Store full word of RT into direct Program Counter offset by N address |
| 6C | 0110 1100 | STXW | ?? | | Store full word of RT into indirect Program Counter offset by N address |
| 6D | 0110 1101 | STXW | ?? | | Store full word of RT into indexed mode register |
| 6E | 0110 1110 | ?? | | | |
| 6F | 0110 1111 | ?? | | | |
| | | | | | |
| 70 | 0111 0000 | JMP | #Literal | #Literal | Jump to literal address (Not possible?) |
| 71 | 0111 0001 | JMP | Direct  | Direct  | Jump to direct address |
| 72 | 0111 0010 | JMP | [Indirect] | [Indirect] | Jump to indirect address |
| 73 | 0111 0011 | JMP | PC+N | | Jump to direct Program Counter offset by N address |
| 74 | 0111 0100 | JMP | [PC+N] | | Jump to indirect Program Counter offset by N address |
| 75 | 0111 0101 | JMP | _W, Mod. | Offset | Jump to indexed mode register |
| 76 | 0111 0110 | SYSCALL | | | Call interrupt level 15 |
| 77 | 0111 0111 | ?? | | | |
| 78 | 0111 1000 | JSR | #Literal | #Literal | Jump to subroutine at literal address (Not possible?) |
| 79 | 0111 1001 | JSR | Direct  | Direct  | Jump to subroutine at direct address (Careful with JSR, check S register) |
| 7A | 0111 1010 | JSR | [Indirect] | [Indirect] | Jump to subroutine at indirect address |
| 7B | 0111 1011 | JSR | PC+N | | Jump to subroutine at Program Counter offset by N address |
| 7C | 0111 1100 | JSR | [PC+N] | | Jump to subroutine at indirect Program Counter offset by N address |
| 7D | 0111 1101 | JSR | _W, Mod. | Offset | Jump to subroutine at indexed mode register |
| 7E | 0111 1110 | ?? | | | Memory banking? |
| 7F | 0111 1111 | ?? | | | Memory banking? |
| | | | | | |
| 80 | 1000 0000 | LDAL | #Literal | #Literal | Load literal address into byte of AL register |
| 81 | 1000 0001 | LDAL | Direct | Direct | Load direct address into byte of AL register |
| 82 | 1000 0010 | LDAL | [Indirect] | [Indirect] | Load indirect address into byte of AL register |
| 83 | 1000 0011 | LDAL | PC+N |  | Load direct Program Counter offset by N address into byte of AL register |
| 84 | 1000 0100 | LDAL | [PC+N] |  | Load indirect Program Counter offset by N address into byte of AL register |
| 85 | 1000 0101 | LDAL | _W, Mod. | Offset | Load indexed register into byte of AL register |
| 86 | 1000 0110 | ?? | | | |
| 87 | 1000 0111 | ?? | | | |
| 88 | 1000 1000 | LDAL | [AW] |  | Load byte from memory address stored in AW into AL register |
| 89 | 1000 1001 | LDAL | [BW] |  | Load byte from memory address stored in BW into AL register |
| 8A | 1000 1010 | LDAL | [XW] |  | Load byte from memory address stored in XW into AL register |
| 8B | 1000 1011 | LDAL | [YW] |  | Load byte from memory address stored in YW into AL register |
| 8C | 1000 1100 | LDAL | [ZW] |  | Load byte from memory address stored in ZW into AL register |
| 8D | 1000 1101 | LDAL | [S] |  | Load byte from memory address stored in S into AL register |
| 8E | 1000 1110 | LDAL | [C] |  | Load byte from memory address stored in C into AL register |
| 8F | 1000 1111 | LDAL | [P] |  | Load byte from memory address stored in P into AL register |
| | | | | | |
| 90 | 1001 0000 | LD | #Literal | #Literal | Load immediate address into full word of AX register |
| 91 | 1001 0001 | LD | AX | Addr. | Load direct address into full word of AX register |
| 92 | 1001 0010 | LD | AX | [Addr.] | Load indirect address into full word of AX register |
| 93 | 1001 0011 | LD | AX | PC+N | Load direct Program Counter offset by N address into full word of AX register |
| 94 | 1001 0100 | LD | AX | [PC+N] | Load indirect Program Counter offset by N address into full word of AX register |
| 95 | 1001 0101 | LD | AX | _[R]_ | Load indexed register into full word of AX register |
| 96 | 1001 0110 | ?? | | | |
| 97 | 1001 0111 | ?? | | | |
| 98 | 1001 1000 | LD | AX | [AX] | Load word from memory address stored in AX into AX register |
| 99 | 1001 1001 | LD | AX | [BX] | Load word from memory address stored in BX into AX register |
| 9A | 1001 1010 | LD | AX | [RT] | Load word from memory address stored in RT into AX register |
| 9B | 1001 1011 | LD | AX | [DX] | Load word from memory address stored in DX into AX register |
| 9C | 1001 1100 | LD | AX | [EX] | Load word from memory address stored in EX into AX register |
| 9D | 1001 1101 | LD | AX | [SP] | Load word from memory address stored in SP into AX register |
| 9E | 1001 1110 | ?? | | | |
| 9F | 1001 1111 | ?? | | | |
| | | | | | |
| A0 | 1010 0000 | ?? | | | |
| A1 | 1010 0001 | ST | AL | Addr. | Store byte of AL register into direct address |
| A2 | 1010 0010 | ST | AL | [Addr.] | Store byte of AL register into indirect address |
| A3 | 1010 0011 | ST | AL | PC+N | Store byte of AL register into direct Program Counter offset by N address |
| A4 | 1010 0100 | ST | AL | [PC+N] | Store byte of AL register into indirect Program Counter offset by N address |
| A5 | 1010 0101 | ST | AL | _[R]_ | Store byte of AL register into indexed register |
| A6 | 1010 0110 | ?? | | | |
| A7 | 1010 0111 | ?? | | | |
| A8 | 1010 1000 | ST | AL | [AX] | Store byte from AL register to memory address stored in AX |
| A9 | 1010 1001 | ST | AL | [BX] | Store byte from AL register to memory address stored in BX |
| AA | 1010 1010 | ST | AL | [RT] | Store byte from AL register to memory address stored in RT |
| AB | 1010 1011 | ST | AL | [DX] | Store byte from AL register to memory address stored in DX |
| AC | 1010 1100 | ST | AL | [EX] | Store byte from AL register to memory address stored in EX |
| AD | 1010 1101 | ST | AL | [SP] | Store byte from AL register to memory address stored in SP |
| AE | 1010 1110 | ?? | | | |
| AF | 1010 1111 | ?? | | | |
| | | | | | |
| B0 | 1011 0000 | ?? | | | |
| B1 | 1011 0001 | ST | AX | Addr. | Store AX register into direct address |
| B2 | 1011 0010 | ST | AX | [Addr.] | Store AX register into indirect address |
| B3 | 1011 0011 | ST | AX | PC+N | Store AX register into direct Program Counter offset by N address |
| B4 | 1011 0100 | ST | AX | [PC+N] | Store AX register into indirect Program Counter offset by N address |
| B5 | 1011 0101 | ST | AX | _[R]_ | Store AX register into indexed register |
| B6 | 1011 0110 | ?? | | | |
| B7 | 1011 0111 | ?? | | | |
| B8 | 1011 1000 | ST | AX | [AX] | Store word from AX register to memory address stored in AX |
| B9 | 1011 1001 | ST | AX | [BX] | Store word from AX register to memory address stored in BX |
| BA | 1011 1010 | ST | AX | [RT] | Store word from AX register to memory address stored in RT |
| BB | 1011 1011 | ST | AX | [DX] | Store word from AX register to memory address stored in DX |
| BC | 1011 1100 | ST | AX | [EX] | Store word from AX register to memory address stored in EX |
| BD | 1011 1101 | ST | AX | [SP] | Store word from AX register to memory address stored in SP |
| BE | 1011 1110 | ?? | | | |
| BF | 1011 1111 | ?? | | | |
| | | | | | |
| C0 | 1100 0000 | LD | BL | #Imm. | Load immediate address into byte of BL register |
| C1 | 1100 0001 | LD | BL | Addr. | Load direct address into byte of BL register |
| C2 | 1100 0010 | LD | BL | [Addr.] | Load indirect address into byte of BL register |
| C3 | 1100 0011 | LD | BL | PC+N | Load direct Program Counter offset by N address into byte of BL register |
| C4 | 1100 0100 | LD | BL | [PC+N] | Load indirect Program Counter offset by N address into byte of BL register |
| C5 | 1100 0101 | LD | BL | _[R]_| Load indexed register into byte of BL register |
| C6 | 1100 0110 | ?? | | | |
| C7 | 1100 0111 | ?? | | | |
| C8 | 1100 1000 | LD | BL | [AX] | Load byte from memory address stored in AX into BL register |
| C9 | 1100 1001 | LD | BL | [BX] | Load byte from memory address stored in BX into BL register |
| CA | 1100 1010 | LD | BL | [RT] | Load byte from memory address stored in RT into BL register |
| CB | 1100 1011 | LD | BL | [DX] | Load byte from memory address stored in DX into BL register |
| CC | 1100 1100 | LD | BL | [EX] | Load byte from memory address stored in EX into BL register |
| CD | 1100 1101 | LD | BL | [SP] | Load byte from memory address stored in SP into BL register |
| CE | 1100 1110 | ?? | | | |
| CF | 1100 1111 | ?? | | | |
| | | | | | |
| D0 | 1101 0000 | LD | BX | #Imm. | Load immediate address into full word of BX register |
| D1 | 1101 0001 | LD | BX | Addr. | Load direct address into full word of BX register |
| D2 | 1101 0010 | LD | BX | [Addr.] | Load indirect address into full word of BX register |
| D3 | 1101 0011 | LD | BX | PC+N | Load direct Program Counter offset by N address into full word of BX register |
| D4 | 1101 0100 | LD | BX | [PC+N] | Load indirect Program Counter offset by N address into full word of BX register |
| D5 | 1101 0101 | LD | BX | _[R]_ | Load indexed register into full word of AX register |
| D6 | 1101 0110 | ?? | | | |
| D7 | 1101 0111 | ?? | | | |
| D8 | 1101 1000 | LD | BX | [AX] | Load word from memory address stored in AX into BX register |
| D9 | 1101 1001 | LD | BX | [BX] | Load word from memory address stored in BX into BX register |
| DA | 1101 1010 | LD | BX | [RT] | Load word from memory address stored in RT into BX register |
| DB | 1101 1011 | LD | BX | [DX] | Load word from memory address stored in DX into BX register |
| DC | 1101 1100 | LD | BX | [EX] | Load word from memory address stored in EX into BX register |
| DD | 1101 1101 | LD | BX | [SP] | Load word from memory address stored in SP into BX register |
| DE | 1101 1110 | ?? | | | |
| DF | 1101 1111 | ?? | | | |
| | | | | | |
| E0 | 1110 0000 | ?? | | | |
| E1 | 1110 0001 | ST | BL | Addr. | Store byte of BL register into direct address |
| E2 | 1110 0010 | ST | BL | [Addr.] | Store byte of BL register into indirect address |
| E3 | 1110 0011 | ST | BL | PC+N | Store byte of BL register into direct Program Counter offset by N address |
| E4 | 1110 0100 | ST | BL | [PC+N] | Store byte of BL register into indirect Program Counter offset by N address |
| E5 | 1110 0101 | ST | BL | _[R]_ | Store byte of BL register into indexed register |
| E6 | 1110 0110 | ?? | | | |
| E7 | 1110 0111 | ?? | | | |
| E8 | 1110 1000 | ST | BL | [AX] | Store byte from BL register to memory address stored in AX |
| E9 | 1110 1001 | ST | BL | [BX] | Store byte from BL register to memory address stored in BX |
| EA | 1110 1010 | ST | BL | [RT] | Store byte from BL register to memory address stored in RT |
| EB | 1110 1011 | ST | BL | [DX] | Store byte from BL register to memory address stored in DX |
| EC | 1110 1100 | ST | BL | [EX] | Store byte from BL register to memory address stored in EX |
| ED | 1110 1101 | ST | BL | [SP] | Store byte from BL register to memory address stored in SP |
| EE | 1110 1110 | ?? | | | |
| EF | 1110 1111 | ?? | | | |
| | | | | | |
| F0 | 1111 0000 | ?? | | | |
| F1 | 1111 0001 | ST | BX | Addr. | Store BX register into direct address |
| F2 | 1111 0010 | ST | BX | [Addr.] | Store BX register into indirect address |
| F3 | 1111 0011 | ST | BX | PC+N | Store BX register into direct Program Counter offset by N address |
| F4 | 1111 0100 | ST | BX | [PC+N] | Store BX register into indirect Program Counter offset by N address |
| F5 | 1111 0101 | ST | BX | _[R]_ | Store BX register into indexed register |
| F6 | 1111 0110 | ?? | | | |
| F7 | 1111 0111 | ?? | | | |
| F8 | 1111 1000 | ST | BX | [AX] | Store word from BX register to memory address stored in AX |
| F9 | 1111 1001 | ST | BX | [BX] | Store word from BX register to memory address stored in BX |
| FA | 1111 1010 | ST | BX | [RT] | Store word from BX register to memory address stored in RT |
| FB | 1111 1011 | ST | BX | [DX] | Store word from BX register to memory address stored in DX |
| FC | 1111 1100 | ST | BX | [EX] | Store word from BX register to memory address stored in EX |
| FD | 1111 1101 | ST | BX | [SP] | Store word from BX register to memory address stored in SP |
| FE | 1111 1110 | ?? | | | |
| FF | 1111 1111 | ?? | | | |