# New Software
The following is a list of all new software that we have written for the Centurion system. Most items are utilities, but there are a few programs that are for fun. Additionally, some files are pure JCL files, some are pure CPL, and some require a mixture of both. Each project has a link to the source code that you can download and check out yourself.

### CED (Centurion Editor)
The Centurion Editor is a wonderful replacement for the very difficult to use [KOMPOZ](https://github.com/Nakazoto/CenturionComputer/wiki/TXT-and-KOMPOZ). CED is incredibly intuitive and easy to use and has been an absolute lifesaver. It is now my go to text editing program on the Centurion.

[For more information on CED and how to use it, click this link.](https://github.com/Nakazoto/CenturionComputer/wiki/CED)

SCREENSHOT OF CED

Author: Ren14500
* CPL Source Code
* JCL Source Code

### BLDMINOS (Build Minimal Operating System)
This was a custom JCL script written to automate building a minimal operating system that was small enough to fit on a single floppy. This was done for the Mini-Centurion that was built for an event in DFW. It was undoubtedly extremely tedious to write this script but it was an absolute life-saver, reducing the size of the OS by around 30 tracks!

For more information on the Mini-Centurion and this build, check out [this video](https://youtu.be/UknPKb3DOeY), as well as [this video](https://youtu.be/sFy0RjcpfOw).

SCREENSHOT OF BLDMINOS

Author: Ren14500
* JCL Source Code

### COPY
This is a simple utility written to make copying files a little more intuitive. The Centurion does have several built in copy utilities, but each one is split up for each individual function. This script simplifies the act of copying greatly. The format to use this script in the OS if it is installed in the "S" folder is as follows (# is the platter):
`S.COPY SOURCEFILE # DESTFILE #`

SCREENSHOT OF COPY

Author: Ren14500
* JCL Source Code

### EMU (UE14500 Emulator)
This is an amazing emulator of the [UE14500 Vacuum Tube Computer](https://github.com/Nakazoto/UEVTC/wiki). The emulator was originally written in period-appropriate style, using the [C programming language](https://en.wikipedia.org/wiki/The_C_Programming_Language) and the [curses library](https://en.wikipedia.org/wiki/Curses_(programming_library)) for terminal I/O. It was then ported to CPL for use on the Centurion, and it is 100% cycle accurate to the real deal.

For more detail on this emulator, check out this video.

SCREENSHOT OF EMU

Author: Ren14500
* CPL Source Code

### HELLO (Hellorld!)
This was a short little program written to run on loop at events. A user can approach, type their name, and get a greeting with a short explanation of the system and how to access some help.

SCREENSHOT OF HELLO

Author: Usagi Electric
* CPL Source Code

### HELP
This is a primarily text only JCL script to provide help to newcomers to the OS. It includes a brief introduction to the OS, JCL, CPL and using CED. Programmatically it is very simple, but hopefully it will help get people on the right track for using the OS. This script can be executed by simply typing `HELP` at the main OS prompt.

SCREENSHOT OF HELP

Author: Usagi Electric
* JCL Source Code

### KEYCODES
This is a short and simple utility that prints the depressed key as well as the hexadecimal scancode the Operating System interprets. This was particularly useful for figuring how how the Centurion OS handles arrow keys as well as the operators on the separate 10-key number pad.

SCREENSHOT OF KEYCODES

Author: Ren14500
* CPL Source Code

### PE01 (Project Euler 01)
This was a programming exercise to learn the ins and outs of programming in CPL. 