# JCL
Using the OS can be confusing at times. There are a collection of JCL (Job Control Language) commands that can be executed at the prompt to perform basic operations. However, more complex jobs are executed from an ASCII script file that contains a collection of JCL commands. We haven't actually found a list of acceptable JCL commands, everything shown below has been pieced together by looking at how the OS actually works, and as such may be woefully incomplete or flat out incorrect.

# Quick Reference JCL List

| JCL Command | Usage |
| ------------- | ------------- |
| .CLR | Clears a physical drive or library. Allows you to reset filesystem parameters. ALL DRIVE OR LIBRARY CONTENTS WILL BE DELETED. |
| .DEL | Deletes a file or library. (# = platter) |
| .DIR | Shows a directory listing (# = platter) |
| .END | Denote the end of a JCL script. WARNING: Do not use .END without a preceding .JOB. Otherwise you are trying to end JCL as a whole. | 
| .ENTER | Waits for input from the console and stores in variable #. | 
| .FORMAT | Formats a physical drive. Allows you to set filesystem parameters. ALL DRIVE OR LIBRARY CONTENTS WILL BE DELETED. | 
| .FSPEC | Get's specifications of a file |
| .GUARD | Applies software protection preventing format/newdsk/etc. |
| .JOB | Starts a JCL job, defining the job name and some parameters. |
| .LOAD | Loads a module in to the current partition. |
| .LOG | Turns on logging (prints JCL information to a device (CRT, printer, etc.)) |
| .NAM | Renames a file. |
| .NEW | Creates a new file. |
| .NOGUARD | Removes software protection allowing format/newdsk/etc. (# = platter) |
| .NOLOG | Turns off log to CRT so unnecessary messages aren't seen |
| .NOTIME | Turns off printing timestamps after commands |
| .PAUSE | Waits for a newline input. |
| .PRI | Sets current terminal priority (1 to 127). This controls how many clock cycles that user gets priority over. |
| .REL | Release file? |
| .REORG | Reorganize a physical drive. This defragments the disk by rewriting it completely to a new drive. |
| .RESTORE | Restore from one drive to another. |
| .RUN | Runs an executable. Executable files start with the letter "X". |
| .SETA | Sets JCL variables up to 10 characters long and also parses mathematical statements. |
| .SETC | Set a JCL variable as a string. |
| .SKIP | Skips forward with an optional condition. |
| .SKIPR | Skips backwards (reverse/rewind) with an optional condition. |
| .STA | Displays operating system status. |
| .START | Starts a blind task. |
| .STOP | Stops the current job. This is meant to stop background jobs like the printer spooler. |
| .TIME | Turns on timestamps in logging. |
| .USE | Set up a file to be used by an executable. |
| .VSPEC | Gets information about the disk volume. |
| .WIPLT | Install WIPL on a drive? |

# Full Explanation for Each JCL Command
## .CLR
Clears a physical drive or library. Allows you to reset filesystem parameters. ALL DRIVE OR LIBRARY CONTENTS WILL BE DELETED.

Physical drive:
```
.CLR <drive> [VOL=<vol>] [DSIZE=<d>] [USIZE=<u>] [FSIZE=<f>]
```
Library:
```
.CLR <lib> ON <drive> [DSIZE=<d>] [USIZE=<u>] [FSIZE=<f>]
.CLR <lib> <drive> [DSIZE=<d>] [USIZE=<u>] [FSIZE=<f>]
```
Parameters:
```
<drive> = physical drive number.
<lib> = library name with trailing '.'.
<vol> = volume name (up to 10 characters).
<d> = size of directory file.
<u> = size of used-sectors file.
<f> = size of free-sectors file.
```
Examples:
```
.CLR 1 VOL=MYDISK
```
  * Erase and reformat drive 1, name it MYDISK, use 1 sector each for the directory, used-sectors, and free-sectors files.
```
.CLR S. ON 0 DSIZE=2T USIZE=2T FSIZE=1S
```
  * Erase the S library on drive 0, use 2 tracks for the directory and used sectors files and 1 sector for the free-sectors file.

See also: .FORMAT JCL command.

## .DEL 
Deletes a file or library.
```
.DEL <file> ON <drive>
.DEL <file> <drive>
```
Parameters:
```
<drive> = physical drive number.
<file> = filename.
```
Examples:
```
.DEL MYFILE 0
```
  * Deletes the file MYFILE on drive 0.
```
  .DEL MYLIB 0
```
  * Deletes the library MYLIB on drive 0.

See also: S.DEL script.

## .DIR 
Displays a directory listing of a physical drive or library.

Physical drive:
```
.DIR <drive> [(template)]
```
Library:
```
.DIR <lib> <drive> [(template)]
```
Parameters:
```
<drive> = physical drive number.
<lib> = library name with trailing '.'.
<template> = template to limit display to matches.
```
The display consists of 7 columns:
```
NAM = Name of file.
TYP = Type of file.
TKS = Number of tracks allocated.
SEC = Number of sectors allocated.
FSI = File Size Increment. This is the allocation chunk size. 
  Initial file size must be a multiple of this value; when the file grows it will grow in chunks this size.
CLS = File class. This value is informational.
DATE = File date.
```
After the list of files is a summary listing the total tracks and sectors used, the tracks and sectors used by the listed files, and the tracks and sectors free.

Examples:
```
.DIR 0
```
  * List the contents of drive 0.
```
.DIR S. 0
```
  * List the contents of the S library on drive 0.
```
.DIR S. 0 (X)
```
  * List the files in the S library on drive 0 that start with X.
```
.DIR S. 0 ( OK )
```
  * List the files in the S library on drive 0 that that have the second and third letters equal to OK.

## .END 
Denote the end of a JCL script. WARNING: Do not use .END without a preceding .JOB. Otherwise you are trying to end JCL as a whole.

## .ENTER 
Waits for input from the console.
```
.ENTER <var>
```
Parameters:
```
<var> = variable name or number to receive the input.
```
Examples:
```
.ENTER 3
```
  * Waits for input. Assigns the value entered to variable 3.