# Operating System
Unfortunately, it has been requested of me by the current IP holder to not freely distribute the OS images that we have backed up. It has been saved in multiple locations throughout the World so we will not be losing the OS anytime soon, however I can't publicly post it up here. However, if you are actively developing new software or hardware for the Centurion and need the OS to continue, please contact me through Discord.

# JCL
Using the OS can be confusing at times. There are a collection of JCL (Job Control Language) commands that can be executed at the prompt to perform basic operations. However, more complex jobs are executed from an ASCII script file that contains a collection of JCL commands. We haven't actually found a list of acceptable JCL commands, everything shown below has been pieced together by looking at how the OS actually works, and as such may be woefully incomplete or flat out incorrect.

## Known JCL List

| JCL Command | Arguments | Usage |
| ------------- | ------------- | ------------- |
| .CLR | .CLR #0, VOL=#1 | Clears argument 0, renames with 1? I think this makes a new file system, but does not format the disk? |
| .DEL | (Folder.)File on # | Delete a file (# = platter) |
| .DIR | (Folder.) on # | Shows a directory listing (# = platter) |
| .END | (none) | Ends currently running program | 
| .ENTER | # | Gets input from user and stores in variable #? | 
| .FORMAT | # | Formats the drive platter/disk at # | 
| .FSPEC | Name | Get's specifications of a file |
| .GUARD | # | Applies software protection preventing format/newdsk/etc. (# = platter) |
| .JOB | ?? | Sets up a job? |
| .LOAD | Name | Loads app module into current working space |
| .LOG | ?? | Log some info to a device (CRT, printer, etc.) |
| .NEW | (Folder.)File on # 'Typ' 1T | Creates a new file. Specify library, name, disk #, type (A=ASCII) and size? |
| .NOGUARD | # | Removes software protection allowing format/newdsk/etc. (# = platter) |
| .NOLOG | ?? | Turns off log to CRT so unnecessary messages aren't seen |
| .NOTIME | none | Disables printing timestamps after commands |
| .PRI | ### | Sets current terminal priority (1 to 127) |
| .REORG | ?? | Like FDISK and COPY *.*? Similar to windows Disk reorg |
| .RUN | (Folder.)Name | Runs an executable. Executable files start with the letter "X". | |
| .SETA | #=value | Sets JCL variables up to 10 characters long. Use number for variables, letters are for known items. DD=Working Drive, CC=??. Also, parses mathematical statements. |
| .SETC | CC=? | Set's JCL variables |
| .SKIP | To Location | Skip next instruction, skip number of lines, skip to a label, etc. |
| .SKIPR | To # if # arg #  | Jump to argument 1 if argument 2? |
| .STA | none | Shows the computer status |
| .TIME | none | Shows the current time / Enables printing timestamps after commands |
| .USE | (Folder.)File on # Sys0 Shar | Direct or redirect an input or output |
| .VSPEC | ?? | Volume Specification |

## JCL Examples

| Example | Result |
| ------------- | ------------- |
| .DEL S.USAGI ON 1 | Deletes the file "USAGI" in the "S" folder on disk 1 |
| .DIR S. ON 1 | Displays the directory of the "S" folder on disk 1 |
| .NEW USAGI ON 1 'A' 1T | Creates a new ASCII file named "USAGI" on disk 1 with a size of 1 track |
| .RUN S.XUSAGI ON 1 | Runs the executable "XUSAGI" in the "S" folder on disk 1 |

# JOB Files
If a job file has already been created and saved as an ASCII file, that job file can be executed by typing the name of the file followed by "ON #", where the # is the disk the file is stored on. For example, if there is a job file called "ORDERF" located on the removable platter (disk 0) and the OS is installed on the fixed platter (disk 1), you would execute that job by typing the following:

`ORDERF ON 0`

If a job file is located within a folder you can execute that job file by typing the folder name followed by a period then the name of the job file. For example, KOMPOZ is the Centurion built text editor and it is stored in the "S" folder, and if that folder is stored on the fixed platter (disk 1), typing the following will execute that program:

`S.KOMPOZ ON 1`

| Known Job | Arguments | Usage |
| ------------- | ------------- | ------------- |
| COPN | S.COPN File # # | Copies a file or folder from one location to another (# = disk) |
| NCOPN | S.NCOPN File # NewFile # | Copies a file one location to another and allows renaming (# = disk) |
| KOMPOZ | S.KOMPOZ | Opens the Text Composition Tool, no arguments required |

# Screenshots
This is the initial boot screen where you input the date and time and it finishes loading fully into the OS.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/BootedScreen.jpg)

Once into the OS, type `.STA` to see the system status.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/StatusDisplay.jpg)

Type `.DIR #` to see a directory listing.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/DirectoryListing.jpg)

The SYSGEN utility is located in the "P" folder and can be used to modify the @OSN system configuration file.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/SysgenUtility.jpg)