# CPL
CPL, or Centurion Programming Language, is the preferred method of programming on the Centurion. Unlike BASIC, CPL gets compiled down to machine code and an executable file is created that will run as fast as it can. CPL works very well for business oriented applications, similar to other languages like COBOL. For more information on CPL, refer to the [CPU6 Programmer's Manual](https://github.com/Nakazoto/CenturionComputer/wiki/CPU6-Programmer's-Manual).

CPL executable programs are only half of the story though. The executable programs are often called from [JCL Script Files](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)), which are written in ASCII files and run directly from within the [Operating System](https://github.com/Nakazoto/CenturionComputer/wiki/Operating-System). 

# Hellorld! Example
The following is an example CPL program that prints "Hellorld!" on the screen.

```
TITLE 'HELLORLD! IN CPL ON A CENTURION'
SYSTEM ZHELLORLD (MAIN,EXP=D)
FILE CRT:SYSIPT,CLASS=0,SEQ
DEFINE M00:'HELLORLD!'
FORMAT F00:C132
ENTRYPOINT CRT
ENTRY
OPEN IO CRT
WRITE (CRT,F00)M00
STOP 0
END
```

# Compiling
To actually compile this program, it must first be typed up in an ASCII file. Follow the steps below to create the ASCII file, edit it, and then compile and execute the program. These steps are written with the Operating System loaded onto the fixed disk (1) and the default disk set to 1.

1. .NEW ZHELLO ON 1 'A' 1S
   * Can be skipped if using KOMPOZ as it will create the file for you
   * File name must have "Z" at the beginning
2. .NEW @SCRE0 ON 1 'E' 1T 
   * Only needs to be done if file doesn't already exist
3. S.KOMPOZ 
   * [KOMPOZ](https://github.com/Nakazoto/CenturionComputer/wiki/TXT-and-KOMPOZ) is a single line editor that can be used to write code into ZHELLO
4. P.CPL HELLO 1 CRT0 X
5. .RUN XHELLO

# Project Euler Question 01
The following is the code for a fancy version of answering Project Euler question #1 with comments explaining the majority of lines. This program was typed into the real hardware on the episode about programming in CPL. [You can watch the full episode here](https://youtu.be/0CgafaxnQ9A).

```
TITLE 'PROJECT EULER IN CPL ON A CENTURION'
SYSTEM ZPE01 (MAIN,EXP=D,LL=80)    ; Main=Not Subroutine, EXP=CPU5/6 Compatability (no comp), LL=Line Length
FILE CRT:SYSIPT,CLASS=0,SEQ    ; File control block, maps to CRT class and sequential use
FORMAT FLIN:C80    ; Set a format for printing: 80 characters (full line)
FORMAT FANS:N9    ; Set a format for printing: 9 numbers (up to 999,999,999)
SET CNT:0    ; Set and declare a variable
SET OPA:0    ; CNT=Count, OPA=Outer Planets Alliance
SET ANS:0    ; ANS= ANSWER, PRO=Progress
SET PRO:0
STRING WAT(1)    ; Declare a string of 1 character in length
ENTRYPOINT CRT    ; Defines symbols that need to be used by other libs.
ENTRY    ; Indicates the start of actual code
OPEN IO CRT    ; Open CRT file declared up top for I/O
WRITE(CRT,FLIN)EJECT    ; Eject the page (clear the screen)
WRITE(CRT,FLIN)'PROBLEM 1: MULTIPLES OF 3 OR 5'
WRITE(CRT,FLIN)'IF WE LIST ALL THE NATURAL NUMBERS BELOW 10 THAT ARE MULTIPLES OF 3 OR 5,'
WRITE(CRT,FLIN)'WE GET 3, 5, 6 AND 9. THE SUM OF THESE MULTIPLES IS 23.'
WRITE(CRT,FLIN)'FIND THE SUM OF ALL THE MULTIPLES OF 3 OR 5 BELOW 1000.'
WRITE(CRT,FLIN)''
LOOP WHILE (CNT.LE.999)    ; Main program loop. Loops while CNT is less than 1000
  OPA=MOD(CNT,3)    ; OPA is set to the remainder of CNT/3
  IF(OPA.EQ.0)DO    ; If that remainder is 0, then add 3 to running total
    ANS=ANS+CNT
  END DO    ; Must have END DO here, even if we're doing ELSE DO next
  ELSE DO    ; We use an ELSE so we don't double up additions for 3 AND 5
    OPA=MOD(CNT,5)
    IF(OPA.EQ.0)ANS=ANS+CNT
  END DO
  OPA=MOD(CNT,10)    ; Every 10 numbers we want to update the status display
  IF(OPA.EQ.0)DO
    IF(PRO.EQ.0)'WAT'="'|'"    ; String assignments are weird
    IF(PRO.EQ.1)'WAT'="'/'"    ; Variable from variable: 'STR1'='STR2'
    IF(PRO.EQ.2)'WAT'="'-'"    ; Variable from literal: 'STR1'="'literal'"
    IF(PRO.EQ.3)'WAT'="'\'"    ; Variable from mixed: 'STR1'="'literal'+STR2"
    CURS(CRT,1,WAT)    ; Moves the cursor back one position, prints the string
    IF(PRO.LE.2)INCR PRO    ; Increment the progress counter
    ELSE PRO=0    ; Reset the progress counter when too high
  END DO
  INCR CNT    ; Increment main counter
END LOOP
WRITE(CRT,FLIN)''
WRITEN(CRT,FLIN)'THE ANSWER IS:'    ; Write to the screen without hitting a newline
WRITE(CRT,FANS)ANS
CLOSE CRT    ; Closes that CRT file
STOP 0    ; Return control to OS with completion code 0
END
```
After compiling and running the above program, this is the result:
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Images/PE01_ans.jpg)

# CPL Command Quick Reference List
| Command | Usage | Notes |
| ----------- | ----------- | ----------- | 
| ABS | ABS (arg) | Absolute Value |
| ADRLST | ADLST (address, address, ...) | |
| BUFFER | BUFFER label (n) [, label (n), label (n), ...] |
| CALL | CALL subroutine [(name, name, ...)] |
| CLOSE | CLOSE file [,file, file, ...] | |
| COPY | COPY label [SYSn] | |
| CPL | CPL | |
| CURB | CURB (file, number) | |
| CURP | CURP (file, column, line) | |
| CURS | CURS (file, number, string) | |
| CURSOR | CURSOR (file, line, column) | |
| DECODE |DECODE (string, format) variable, variable, ... | |
| DECR | DECR integer [,n] | |
| DECREMENT | DECREMENT integer [,n] | |
| DEFINE | DEFINE label:'string'[,label:'string', ...]| |
| DIRECT | DIRECT | |
| DUMP | DUMP (address1, address2) | |
| EJECT | EJECT | |
| ENCODE | ENCODE (string, format) variable, variable, ...| |
| END | END | |
| END DO | END DO | |
| ENDFILE | ENDFILE file [,file, file, ...] | |
| END LOOP | END LOOP | |
| ENDREC | ENDREC | |
| ENTRY | ENTRY | |
| ENTRYPOINT | ENTRYPOINT label [,label, label, ...] | |
| EQUATE | EQUATE label, expression | |
| EXTERNAL | EXTERNAL label [,label, label, ...]  | |
| FILE | FILE file: SYSccc, [access], [CLASS=n], [BUFFER=n, buffer], [RECSIZ=n], [KEY=integer], [FILTYP=c], [LST=routine] | |
| FORMAT | FORMAT format: specification, specification, ... | |
| FREE | FREE (file) | |
| FRER | CALL FRER (file) | |
| GETR | CALL GETR (file, record) | |
| GO TO (Conditional) | GO TO (label, label, ...) ON expression | |
| GO TO (Unconditional) | GO TO label | |
| GTIME (Integer) | GTIME (INTEGER, integer) | |
| GTIME (String) | GTIME (STRING, string) | |
| HLDR | CALL HLDR (file) | |
| HOLD | HOLD (file) | |
| IF | IF (value operator value) action | |
| IF-DO | IF (value operator value) DO / actions / END DO | |
| IF-DO-ELSE | IF (value operator value) DO / actions / END DO / ELSE action | |
| IF-DO-ELSE DO | IF (value operator value) DO / actions / END DO / ELSE DO / actions / END DO | |
| IF-DO-Null-ELSE | IF (value operator value) DO / actions / END DO / ELSE | |
| IF-ELSE | IF (value operator value) action / ELSE action | |
| IF-ELSE DO | IF (value operator value) action / ELSE DO / actions / END DO | |
| IF-Null-ELSE | IF (value operator value) action / ELSE | |
| IF(x) | IF (value) action | |
| IFSTRING or IFS | IFSTRING (string operator string) action | |
| IFSTRING-DO or IFS-DO | IFSTRING (string operator string) DO / actions / END DO | |
| IFSTRING-DO-ELSE or IFS-DO-ELSE | IFSTRING (string operator string) DO / actions / END DO / ELSE action | |
| IFSTRING-DO-ELSE DO or IFS-DO-ELSE DO | IFSTRING (string operator string) DO / actions / END DO / actions / END DO | |
| IFSTRING-DO-Null-ELSE or IFS-DO-Null-ELSE | IFSTRING (string operator string) DO / actions / END DO / ELSE | |
| IFSTRING-ELSE or IFS-ELSE | IFSTRING (string operator string) action / ELSE action | |
| IFSTRING-ELSE DO or IFS-ELSE DO | IFSTRING (string operator string) action / ELSE DO / actions / END DO | |
| IFSTRING-Null-ELSE or IFS-Null-ELSE | IFSTRING (string operator string) action / ELSE | |
| INCR | INCR integer [,n] | |
| INCREMENT |INCREMENT integer [,n] | |
| INTEGER | INTEGER label [,label, label, ...] | |
| LDATE | LDATE (form) [,label] | |
| LEN | LEN (arg) | |
| LOAD | LOAD (mask, label, option) [(name, name, ...)] | |
| LOOP | LOOP j (a, b, c) | |
| LOOP WHILE | LOOP WHILE (value operator value) | |
| MAX | MAX (arg1, arg2, ...) | |
| MIN | MIN (arg1, arg2, ...) | |
| MOD | MOD (arg1, arg2) | |
| NOTE | NOTE (file, integer) | |
| OPEN | OPEN access file / or / OPEN access (file, ...) [,access (file, ...) ,...] | |
| ORIGIN | ORIGIN address | |
| PAGE EJECT | PAGE EJECT | |
| POINT | POINT (file, integer) | |
| PRINT OFF | PRINT OFF | |
| PRINT OFF,COM | PRINT OFF [,COM] | |
| PRINT ON | PRINT ON | |
| PUTR | CALL PUTR (file, record) | |
| READ | READ (file, format) variable, variable, ... | |
| READB | READB (file, record) | |
| RECORD | RECORD record (n) | |
| RESET | RESET file [,file,file,...] | |
| RETRIEVE | RETRIEVE (type, location [,location, ...])| |
| RETURN | RETURN | |
| RETURN TO | RETURN/ TO label | |
| REWIND | REWIND file [,file, file, ...] | |
| ROUND | ROUND (arg1, arg2) | |
| SDATE | SDATE (form, label) | |
| SET | SET  label : n [,label:n, label:n, ...] | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |