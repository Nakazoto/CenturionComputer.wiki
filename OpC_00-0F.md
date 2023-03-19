# OpCodes 0x00 ~ 0x0F

## 0x00: HLT
Halts the CPU6

The HLT instruction will check the current interrupt level. If the interrupt level is 15, then the CPU6 enters the Halt state which can be exited with a backplane interrupt or DMA interrupt, or by toggling the R or I dip switches. If the interrupt level is not 15, then HLT will trigger an [abort trap](https://github.com/sjsoftware/centurion-cpu6/wiki/Abort-Trap) with value 1.

Examples:
* `HLT`
  * Hex: `00`

## 0x01: NOP
No operation.

NOP does not have any microcode, the initial instruction decoding provides the microcode address for the start of the instruction loop.

Examples:
* `NOP`
  * Hex: `01`

## 0x02: SF
Set the fault flag. Other flags are unaffected.

Examples:
* `SF`
  * Hex: `02`

## 0x03: RF
Reset the fault flag to zero. Other flags are unaffected.

Examples:
* `RF`
  * Hex: `03`