# Scrapbook
If you're here, congratulations, you found my playground for trying to figure out how best to organize stuff so that it fits within Discord's Wiki formatting. This is not an official page of the Wiki.

# Suffix
Suffixes are added to the end of OpCodes to designate the type of addressing used. Note, each OpCode has its own defined suffix. A different suffix changes the OpCodes hex value.
| Suffix | Usage |
| - | --------- |
| = | Immediate |
| / | Direct |


# OpCode List
This is a list of all the OpCodes and the mnemonic they use in P.ASM. However, their actual usage is far more complex. Scroll further down more detailed explanations on each code.

| Hex | Code | _ | Hex | Code | _ | Hex | Code | _ | Hex | Code |
| --- | ---- | - | --- | ---- | - | --- | ---- | - | --- | ---- |
| 00 | HLT | _ | 01 | NOP | _ | 02 | SF | _ | 03 | RF|
| 04 | EI | _ | 05 | DI | _ | 06 | SL | _ | 07 | RL |
| 08 | CL | _ | 09 | RSR | _ | 0A | RI | _ | 0B | Illegal |
| 0C | SYN | _ | 0D | PCX | _ | 0E | DLY | _ | 0F | RSV |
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


