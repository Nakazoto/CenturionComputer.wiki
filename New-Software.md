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

