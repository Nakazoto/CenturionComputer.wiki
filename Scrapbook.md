# Scrapbook
If you're here, congratulations, you found my playground for trying to figure out how best to organize stuff so that it fits within Discord's Wiki formatting. This is not an official page of the Wiki.

# Suffixes and Building the OpCode
Suffixes are a major key to using Centurion assembly. Each assembly statement consists of:
* A Base mnemonic (eg. `LDA` for LoaD A register)
  * Refer to the OpCode List below for more information.
* A size suffix (eg. `LDAB` for LoaD A register Byte)
  * No suffix means to perform the operation on the entire register. The suffix 'B' means to use the low-order byte of the register: AL, BL, XL, YL, ZL, SL, CL, PL. The high-order byte of the register (AU, BU, XU, YU, ZU, SU, CU, PU) is unaffected.
* An addressing mode (eg. `LDAB/` for LoaD A register Byte with direct value)
  * Used for instructions that access memory. The suffixes and their usage can be quite complex. Refer to the following section for more information.

### Addressing Modes
Addressing modes are a type of suffix added to the base mnemonic+size suffix and used for instructions that access memory. The suffixes are as follows:
| Suffix | Usage | Notes |
| - | --------- | --------- |
| = | Literal | The byte or word argument to the instruction is used as the value. |
| / | Direct | The word argument to the instruction is used as the address in memory to get the value from. |
| $ | Indirect | The word argument to the instruction is used as the address of a word in memory which is used as the address to get the value from. |
|   | Relative | (This a space character, not a blank) The argument to the instruction is taken as a displacement from PC, or if it is a label, the displacement is calculated. The displacement must be in the range [-128,127] and is relative to the start of the next instruction. The displaced address is used as the address in memory to get the value from. |
| * | Relative Indirect | The argument to the instruction is taken as a displacement from PC, or if it is a label, the displacement is calculated. The displacement must be in the range [-128,127] and is relative to the start of the next instruction. The displaced address is used as the address of a word in memory which is used as the address to get the value from. | 
| + | Indexed Addressing | See below. |
| - | Indexed Addressing | See below. |

### Indexed Addressing
Either '+' or '-' suffix works. There are 12 sub-modes of this mode, controlled by suffixing the argument to the instruction:
* ' ': use the register as an address.
* '+': use the register as an address, then increment the register by 1 (if 'B' suffix on the mnemonic) or 2 (if no 'B' suffix).
* '-': decrement the register by 1 (if 'B' suffix on the mnemonic) or 2 (if no 'B' suffix), then use the register as an address.
* TODO: 3 modes for indirect - syntax currently unknown.
* ',nnn': use the register plus the displacement nnn as an address.
* '+,nnn': use the register plus the displacement nnn as an address, then increment the register by 1 (if 'B' suffix on the mnemonic) or 2 (if no 'B' suffix).
* '-,nnn': decrement the register by 1 (if 'B' suffix on the mnemonic) or 2 (if no 'B' suffix), then use the register plus the displacement nnn as an address.
* TODO: 3 modes for indirect displaced - syntax currently unknown.
* The indexed addressing suffixes are also used for implicit indexing, which is just a shorter way to encode some operations that don't require post-increment or pre-decrement. When the low nibble of a memory opcode is 8-F, it is implicit indexing and allows for a single-byte encoding instead of a two-byte encoding to accomplish the same thing.

# OpCode List
This is a list of all the OpCodes and the mnemonic they use in P.ASM. However, their actual usage is far more complex. Scroll further down more detailed explanations on each code.

| Hex | Code | _ | Hex | Code | _ | Hex | Code | _ | Hex | Code |
| --- | ---- | - | --- | ---- | - | --- | ---- | - | --- | ---- |
| 00 | HLT | _ | 01 | NOP | _ | 02 | SF | _ | 03 | RF|
| 04 | EI | _ | 05 | DI | _ | 06 | SL | _ | 07 | RL |
| 08 | CL | _ | 09 | RSR | _ | 0A | RI | _ | 0B | Illegal |
| 0C | SYN | _ | 0D | PCX | _ | 0E | DLY | _ | 0F | RSV |
| | | | | | | | | | | |
| 10 | BL | _ | 11 | BNL | _ | 12 | BF | _ | 13 | BNF|
| 14 | BZ | _ | 15 | BNZ | _ | 16 | BM | _ | 17 | BP |
| 18 | BGZ | _ | 19 | BLE | _ | 1A | BS1 | _ | 1B | BS2 |
| 1C | BS3 | _ | 1D | BS4 | _ | 1E | BI | _ | 1F | BCK |
| | | | | | | | | | | |
| 80 | LDAB= | _ | 81 | LDAB/ | _ | 82 | LDAB? | _ |83 | LDAB? |

# OpCode Breakdown
This is a breakdown of each OpCode, how it can be used and the appropriate syntax to use to ensure the assembly is compatible with P.ASM.

## 0x00: HLT
Halts the CPU.

0x00: `HLT`

## 0x01: NOP
No operation.

0x01: `NOP`

## 0x80 ~ 0x85, 0x88 ~ 0x8F: LDAB
Load A register byte.

Some extra text here talking about addressing modes.

* 0x80: `LDAB= X'01'`
  * This loads the immediate value 0x01 into the A register byte.
* 0x81: `LDAB/ X'0100'`
  * This loads the byte stored at 0x0100 in memory directly into the A register byte.