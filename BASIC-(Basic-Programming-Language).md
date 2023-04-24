# BASIC
Surprisingly, Centurion did include BASIC in some form on the OS. However, it is not like the typical BASIC we think about. It is instead compiled into an executable, but that executable can only be run if the Basic Monitor has been loaded. Other than that, the BASIC language does behave like fairly typical [Integer BASIC](https://en.wikipedia.org/wiki/Integer_BASIC). It is interesting to note that Centurion BASIC does support UPSI and PUPSI, meaning it has the ability to pass values back and forth with [JCL](https://github.com/Nakazoto/CenturionComputer/wiki/JCL-(Job-Control-Language)) scripts. This really elevates the usefulness of BASIC on the Centurion.

INSERT SCREENSHOT HERE

# Hellorld! Example
The following is an example BASIC program that prints "Hellorld!" 10 times on the screen.

```
10 FOR I = 1 TO 10
20 PRINT "HELLORLD!"
30 NEXT I
```

# Compiling
To actually compile this program, it must first be typed up in an ASCII file. Follow the steps below to create the ASCII file, edit it, and then compile and execute the program. These steps are written with the Operating System loaded onto the fixed disk (1) and the default disk set to 1.

1. .NEW ZHELLO ON 1 'A' 1S
   * Can be skipped if using CED as it will create the file for you
   * File name must have "Z" at the beginning
2. .NEW @SCRE0 ON 1 'E' 1T 
   * Only needs to be done if file doesn't already exist
3. S.CED
   * [CED](https://github.com/Nakazoto/CenturionComputer/wiki/CED) is a wonderful line editor that can be used to write code into ZHELLO
4. P.BASIC HELLO 1 CRT0 X
5. .LOAD BASIC
   * Must be run once to load the basic monitor.
5. .RUN XHELLO

# BASIC Command Quick Reference List
This was reverse engineered using Ren's excellent decompiler.
| Command | Usage | Notes |
| ----------- | ----------- | ----------- | 
| ABS | ABS (arg) | Absolute Value |