# Programming
General information on programming here.

# CPL
CPL, or Centurion Programming Language, is the preferred method of programming on the Centurion. Unlike BASIC, CPL gets compiled down to machine code and an executable file is created that will run as fast as it can. CPL works very well for business oriented applications, similar to other languages like COBOL. For more information on CPL, refer to the [CPU6 Programmer's Manual](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Programmer's-Manual).

The following is an example CPL program that prints "Hellorld!" on the screen.

`TITLE "HELLORLD! IN CPL ON A CENTURION"`

`SYSTEM ZHELLORLD (MAIN,EXP=D)`

`FILE CRT:SYSIPT,CLASS=0,SEQ`

`DEFINE M00:'HELLORLD!'`

`FORMAT F00:C132`

`ENTRYPOINT CRT`

`ENTRY`

`OPEN IO CRT`

`WRITE (CRT,F00)M00`

`STOP 0`

`END`

* TITLE "HELLORLD! IN CPL ON A CENTURION"
* SYSTEM ZHELLORLD (MAIN,EXP=D)
* FILE CRT:SYSIPT,CLASS=0,SEQ
* DEFINE M00:'HELLORLD!'
* FORMAT F00:C132
* ENTRYPOINT CRT
* ENTRY
* OPEN IO CRT
* WRITE (CRT,F00)M00
* STOP 0
* END

To actually compile this program, it must first be typed up in an ASCII file. Follow the steps below to create hte ASCII file, edit it, and then compile and execute the program.

1. .NEW ZHELLO ON 1 'A' 1T
   * Can be skipped if using KOMPOZ as it will create the file for you
   * File name must have "Z" at the beginning
2. .NEW @SCRE0 ON 1 'E' 1T 
   * Only needs to be done if file doesn't already exist
3. S.KOMPOZ 
   * [KOMPOZ](https://github.com/Nakazoto/CenturionComputer/wiki/TXT-and-KOMPOZ) is a single line editor that can be used to write code into ZHELLO
4. P.CPL HELLO 1 CRT0 X
5. .RUN XHELLO

# ASM
Programming in assembly.

# BASIC
Programming in BASIC.