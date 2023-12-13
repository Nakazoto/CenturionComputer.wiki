# Decompiled Source
Ren14500 has been building a phenomenally good disassembler to start taking apart system source files and turn them into genuine Centurion assembly. The resulting assembly is accurate enough that it can be reassembled using [P.ASM](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions). We do not have the source code for the original Operating System, so this is as close as we can get to peering into the inner workings and seeing how things function.

# Example (XSMCB)
This is a decompiled example of the executable "XSMCB." The "X" stands for "eXecutable" and "SMCB" stands for "Set Mux Control Byte." 
```
* Label naming:
* ENTRY = Main entry point
* ENTnn = Additional entry point
* B = Byte
* D = Displaced branch/jump target
* F = Function JSR target
* I = 32-bit integer
* J = Jump target
* L = Label (generic)
* N = Bignum
* P = Pointer
* S = String
* W = Word
*
8000:      DB    0,100      ; =0x00,0x0064
*
* Function ENTRY
*
8064:ENTRY XFR=  ENTRY,S    ; =0x8064 =32868(-32668) [Transfer immediate to S]
8068:      SVC   X'5C'      ; =92 [Service call GBKV - get OS block value]
806a:      DB    X'00'      ; =0x00 =0 =NUL [TODO: arg1]
806b:      DB    X'01'      ; =0x01 =1 [TODO: arg2]
806c:      DB    X'15'      ; =0x15 =21 [TODO: arg3]
806d:W806D DW    W806D      ; =0x806d =32877(-32659) [address to store block value]
806f:      LDB=  W807C      ; =0x807c =32892(-32644) [Load B with immediate]
8072:      SVC   X'5D'      ; =93 [Service call PBKV - set OS block value]
8074:      DW    X'0101'    ; =0x0101 =257 [TODO: arg1]
8076:      DB    X'19'      ; =0x19 =25 [TODO: arg2]
8077:      DW    W806D      ; =0x806d =32877(-32659) [address to read block value]
8079:      SVC   X'0A'      ; =10 [Service call EXIT - exit to OJX00]
807b:      DB    X'FF'      ; =0xff =255(-1) [completion code]
*
807c:W807C DW    X'0000'    ; =0x0000 =0 =NUL,NUL
807e:ENDPT
```

## Decompiled Files

### Boot
| File | Notes | Link |
| --------- | ---------- | --------- |
| CPU4 Autoload | ROM located on [DSK/AUT board](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards) to bootstrap CPU4 systems | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/autoload.asm) |
| CPU5 Early Bootstrap | ROM located on [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) to bootstrap [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) systems off the [Hawk Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Hawk-Drive) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/cfeitboot.asm) |
| CPU5 Late Bootstrap | ROM located on [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) to bootstrap [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) systems off the [Hawk Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Hawk-Drive) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/cpu5boot.asm) |
| CPU6 Bootstrap | ROM located on [Backplane](https://github.com/Nakazoto/CenturionComputer/wiki/Backplane) to bootstrap [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) systems to D= prompt | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/cpu6boot.asm) |
| FDIPL | [Warrex Initial Program Loader](https://github.com/Nakazoto/CenturionComputer/wiki/WIPL-and-LOAD) unique to the [floppy drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Floppy-Drive) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/fdipl.asm) |
| CPU5 WIPL | CPU5 [Warrex Initial Program Loader](https://github.com/Nakazoto/CenturionComputer/wiki/WIPL-and-LOAD) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/cpu5wipl.asm) |
| CPU6 WIPL | CPU6 [Warrex Initial Program Loader](https://github.com/Nakazoto/CenturionComputer/wiki/WIPL-and-LOAD) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/wipl.asm) |

### CPU5 OpSys
| File | Notes | Link |
| --------- | ---------- | --------- |
| XPDIR | Essential part of CPU5 OpSys | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xpdir.asm) |

### CPU6 OpSys
| File | Notes | Link |
| --------- | ---------- | --------- |
| OJX00 | Main [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) parser. Prints "CRT0 READY", launches other @OJX files | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx00.asm) |
| OJX02 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.FSPEC` and `.DSPEC`| [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx02.asm) |
| OJX03 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.STA` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx03.asm) |
| OJX04 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) `.START, .STOP, .LOG, .NOLOG, .PRI, .TIME, .NOTIME, .DUMP, .NODUMP, .MULTP` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx04.asm) |
| OJX07 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.IOA` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx07.asm) |
| OJX11 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.FORMAT` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx11.asm) |
| OJX16 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.REL` and `.CODE` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx16.asm) |
| OJX17 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.SETA` and `.SETC` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx17.asm) |
| OJX18 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.SKIP` and `.SKIPR` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx18.asm) |
| OJX19 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.JOB` and `.PARM` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx19.asm) |
| OJX23 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.VOL` and `.VSPEC` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx23.asm) |
| OJX24 | [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) command `.PAUSE, .ENTER, .GUARD, .NOGUARD` | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/ojx24.asm) |
| TX002 | OpSys transient file:  | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx002.asm) |
| TX003 | OpSys transient file:  | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx003.asm) |
| TX004 | OpSys transient file: get string date | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx004.asm) |
| TX009 | OpSys transient file: load private library | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx009.asm) |
| TX010 | OpSys transient file: get integer date | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx010.asm) |
| TX011 | OpSys transient file: convert date in GRIN to INTEGER | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx011.asm) |
| TX012 | OpSys transient file: gets the current date of a file into the A register | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx012.asm) |
| TX013 | OpSys transient file: sets the date on a file from the A register | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx013.asm) |
| TX014 | OpSys transient file: open file by name/disk | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx014.asm) |
| TX015 | OpSys transient file: performs low level disk I/O | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/tx015.asm) |
| PD000 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd000.asm) |
| PD001 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd001.asm) |
| PD002 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd002.asm) |
| PD003 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd003.asm) |
| PD004 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd004.asm) |
| PD005 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd005.asm) |
| PD006 | OpSys predriver for MUX terminal | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/pd006.asm) |

### P Folder Assembler/Compiler Related
| File | Notes | Link |
| --------- | ---------- | --------- |
| OSLIB6 | Implements a variety of CPL functions (LEN, MOD, MIN, MAX, etc.), as well as other useful functions | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/oslib6.asm) |

### Executables
| File | Notes | Link |
| --------- | ---------- | --------- |
| BASIC Monitor | Called to load the [BASIC](https://github.com/Nakazoto/CenturionComputer/wiki/BASIC-(Basic-Programming-Language)) monitor to allow BASIC executables to run| [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/basic.asm) |
| KOMPOZ | Executable for the [KOMPOZ text editor](https://github.com/Nakazoto/CenturionComputer/wiki/TXT-and-KOMPOZ) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/kompoz.asm) |
| XASSM | Assembler that builds [CPU6](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Board) machine code from [Assembly code](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xassm.asm) |
| XASSM5 | Assembler that builds [CPU5](https://github.com/Nakazoto/CenturionComputer/wiki/CPU5-Board) machine code from [Assembly code](https://github.com/Nakazoto/CenturionComputer/wiki/Instructions) | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xassm5.asm) |
| XBCOM | Called to compile a [BASIC](https://github.com/Nakazoto/CenturionComputer/wiki/BASIC-(Basic-Programming-Language)) program into pseudocode | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xbcom.asm) |
| XEJECT | Simply clears the screen | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xeject.asm) |
| XHEXLST | Hexadecimal viewer | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xhexlst.asm) |
| XLINK | Interactive linker used when compiling executables | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xlink.asm) |
| XSDUMP | Hex dumper and editor | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xsdump.asm) |
| ZSDUMP | Recreated CPL source code for XSDUMP | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/zsdump.txt) |
| XSMCB | Sets the control byte of the [MUX board](https://github.com/Nakazoto/CenturionComputer/wiki/MUX-Board) to change baud rate, data, etc. | [Link](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Decompiled%20Assembly/xsmcb.asm) |