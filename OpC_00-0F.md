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

## 0x04: EI
Enable interrupt

Examples:
* Text
  * Text

## 0x05: DI
Disable interrupt

Examples:
* Text
  * Text

## 0x06: SL
Set link/carry

Examples:
* Text
  * Text

## 0x07: RL
Reset link/carry

Examples:
* Text
  * Text

## 0x08: CL
Complement/invert link/carry

Examples:
* Text
  * Text

## 0x09: RSR
Return from subroutine

Examples:
* Text
  * Text

## 0x0A: RI
Return from interrupt

Examples:
* Text
  * Text

## 0x0B: Illegal Operation
Illegal instructions will trigger an abort trap. The instruction 0B has a different initial instruction decoding from the rest of the illegal instructions. On the EE200 this is an RIM instruction. It's possible that this instruction was never used by Centurion and was replaced by a user mode instruction on the CPU5. Possibly it was removed from the CPU6 as it was replaced by another instruction.

## 0x0C: SYN
Text

Examples:
* Text
  * Text
 
## 0x0D: PCX
Transfer PC to X

Examples:
* Text
  * Text

## 0x0E: DLY
4.55 ms delay

Examples:
```
DELY  **DLY**                   ; 4.55ms delay
      DCR      Y            ; Decrement Y value
      BNZ      DELY         ; Branch if Not Zero to DELY
      RSR                   ; Return from Subroutine
```
This is short delay subroutine that counts down the Y value and loops back to the label DELY until the Y value reaches 0, at which point it returns from the subroutine. Each time it loops back to the label, it executes the DLY instruction, which cause the CPU to delay for 4.55ms. If the Y value is 0x0F, the subroutine will loop 16 times, resulting in a delay of 72.8ms.

## 0x0F: RSV
Return from SVC

Examples:
* Text
  * Text