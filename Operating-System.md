# Operating System
Unfortunately, it has been requested of me by the current IP holder to not freely distribute the OS images that we have backed up. It has been saved in multiple locations throughout the World so we will not be losing the OS anytime soon, however I can't publicly post it up here. However, if you are actively developing new software or hardware for the Centurion and need the OS to continue, please contact me through Discord.

# Usage
Using the OS can be confusing at times. There are a collection of JCL (Job Control Language) commands that can be executed at the prompt to perform basic operations. However, more complex jobs are executed from an ASCII script file that contains a collection of JCL commands. We haven't actually found a list of acceptable JCL commands, everything shown below has been pieced together by looking at how the OS actually works, and as such may be woefully incomplete or flat out incorrect.

| JCL Command | Arguments | Usage |
| ------------- | ------------- | ------------- |
| .DEL | ?? | Deletes a file? Variable? |
| .DIR | (.FOLDER) # | Shows a directory listing (# = platter) |
| .END | (none) | Ends currently running program |
| .ENTER | # | Gets input from user and stores in variable #? |
| .FORMAT | # | Formats the drive platter/disk at # |
| .FSPEC | ?? | Gets information on a file? |
| .JOB | ?? | Sets up a job? |
| .LOAD | Name | Loads something (to where and to do what with?) |
| .LOG | ?? | ?? |
| .NEW | ?? | Creates a new variable? File maybe? |
| .NOLOG | ?? | ?? |
| .NOTIME | ?? | ?? |
| .PRI | ### | Sets current terminal priority (1 to 127) |
| .REORG | ?? | Like FDISK and COPY *.*? |
| .RUN | Name | Runs an executable |
| .SETA | CC=#, DD=# | "DD=" sets current working drive, "CC=" ?? |
| .SETC | CC=? | ?? |
| .SKIP | ?? | Skip next instruction if condition is met? |
| .SKIPR | To # if # arg #  | Jump to argument 1 if argument 2? |
| .STA | none | Shows the computer status |
| .TIME | none | Shows the current time |
| .USE | ?? | Use a variable for something? |
| .VSPEC | ?? | ?? |

# Screenshots
This is the initial boot screen where you input the date and time and it finishes loading fully into the OS.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/BootedScreen.jpg)

Once into the OS, type `.STA` to see the system status.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/StatusDisplay.jpg)

Type `.DIR #` to see a directory listing.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/DirectoryListing.jpg)

The SYSGEN utility is located in the "P" folder and can be used to modify the @OSN system configuration file.
![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Operating%20System/SysgenUtility.jpg)