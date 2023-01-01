# S.TXT and S.KOMPOZ
TXT and KOMPOZ are the two text editors included in the Centurion utilities folder "S". KOMPOZ was mostly used for documentation and TXT seems to have mostly been used for writing software. Both programs are very similar, however KOMPOZ includes more word processing functionality like indents or tabs. Neither of the programs are WYSIWYG and require a good mental image of the document in order to keep track of line pointer position and overall composition. In this way, they are more similar to programs like [ED](https://en.wikipedia.org/wiki/Ed_(text_editor)) or [VI](https://en.wikipedia.org/wiki/Vi).

# S.KOMPOZ
Using KOMPOZ is slightly more user friendly than TXT in that it does not require the file being worked on to have been created before hand, it can create the file itself. Opening KOMPOZ, creating a new file, and getting into the editor looks like this (screenshots taken using [Meisaka's brilliant emulator](https://github.com/Nakazoto/CenturionComputer/wiki/Meisaka's-Web-Based-Emulator)):

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Kompoz/KOMPOZ1.jpg)

Once at the KOMPOZ main prompt, all actions are enacted through shortcut keys. Unfortunately, we do not have any documentation for either KOMPOZ or TXT, so these have been figured out through trial and error.

| Key | Action | Notes |
| ------------- | ------------- | ------------- |
| A | Illegal parameter | No action/not supported? |
| B | Illegal parameter | No action/not supported? |
| C | ??? | One parameter, looks through file for a line and moves to it in some way |
| D | Delete/Replace Text | One/Two parameter(s), deletes the parameter text from the current line or "equality not found". Pressing ENTER deletes entire line. Second prompt replaces deleted text with the entered text. |
| E | End of File | Writes to IO file? Can be used to delete contents in the file |
| F | Find | Find Y/N prompt, Y takes parameter |
| G | Illegal parameter | No action/not supported? |
| H | Illegal parameter | No action/not supported? |
| I | Insert Text | Two parameters, first prompt string defines where insert starts in the current line. Pressing ENTER starts inserting at end of line. 
 Second prompt is the text to be inserted.  |
| J | Sys Number? | One parameter: "SYS number", number must be > 1 and be bound from JCL before run |
| K | New Text/Pre-insert? | One optional parameter (a stop word). Switches to edit?/pre-insert mode (lines are entered into the buffer before the current line). If STOP WORD was specified and typed in edit mode, it is written to the buffer and returns to command mode. Ctrl-J to exit edit mode and return to command mode. |
| L | Illegal parameter | No action/not supported? |
| M | Illegal parameter | No action/not supported? |
| N | Next Line | Writes current line to output and reads next line for input to become the current line. |
| O | Output | Asks the following: "Continuous forms?" (Answer Y or N), "Inserts?" (Answer Y or N), "Enter copies" (Answer with a number), "Enter starting page" (Answer with a number), "Console display?"  (Answer Y or N), "Wait?"  (Answer Y or N), "Align forms, type CR"  (Answer Y or N). It then prints out the currently opened file and scrolls past. This might be for printing on an external printer? |
| P | Print current line? | One parameter, show file up to entered string and move insert point |
| Q | Quit KOMPOZ | Does what it says on the tin |
| R | Nothing? | Does nothing? |
| S | Substitute | Gives a second prompt to enter word, gives a third prompt to enter word, somehow you can finish the substitution setup, then asks "Wait?" (Answer Y or N). Then says "Substitutions = 0" (or number of substitutions). Still unsure of actual operation. |
| T | Top | Rewind and re-read file, any changes are discarded) |
| U | File Number | Prints the file numbers: i.e "IN=SYS000, OUT=SYS001" |
| V | Illegal parameter | No action/not supported? |
| W | ??? | Copies some of the input buffer to the output buffer? |
| X | Save? | Swaps in and out files, reads+writes (remaining buffer?) |
| Y | Illegal parameter | No action/not supported? |
| Z | ??? | Seems to copy some? of input buffer to the output buffer (different from W though) |

# S.TXT
TXT is very similar in usage to KOMPOZ, however, you must create a new file before entering the program. This can be done using the [JCL command](https://github.com/Nakazoto/CenturionComputer/wiki/Operating-System) ".NEW". Here is an example for creating a file called "USAGI" in the folder called "O" on the fixed platter disk #1 with the file type of ASCII and (I believe) a size of 1 track:

`.NEW O.USAGI ON 1 'A' 1T`

After the new file has been created, S.TXT can be started. However, the file and disk that the file is stored on must be specified.

`S.TXT USAGI 1`

After TXT has started, it will ask for the current folder where the file is stored, at this prompt type we will type "O" as that is where our file is stored. This will get us to main prompt of TXT (screenshots taken using [Meisaka's brilliant emulator](https://github.com/Nakazoto/CenturionComputer/wiki/Meisaka's-Web-Based-Emulator)).

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/Kompoz/TXT.jpg)

Once at the TXT main prompt, all actions are enacted through shortcut keys. Unfortunately, we do not have any documentation for either KOMPOZ or TXT, so these have been figured out through trial and error.

| Key | Action | Notes |
| ------------- | ------------- | ------------- |
| A | Illegal parameter | No action/not supported? |
| B | Illegal parameter | No action/not supported? |
| C | ??? | One parameter, looks through file for a line and moves to it in some way |
| D | Delete/Replace Text | One/Two parameter(s), deletes the parameter text from the current line or "equality not found". Pressing ENTER deletes entire line. Second prompt replaces deleted text with the entered text. |
| E | End of File | Writes to IO file? Can be used to delete contents in the file |
| F | Find | Find Y/N prompt, Y takes parameter |
| G | Illegal parameter | No action/not supported? |
| H | ??? | One optional parameter (a stop word). "TAB=/" number parameter (>=0 ?) (amount of indent). "TAB CHARACTER=/" 1 optional char (newline for none). Switches to edit mode. If STOP WORD was specified and typed in edit mode, it is written to the buffer and returns to command mode, if TAB CHARACTER is pressed while in edit mode, writes TAB number of spaces instead. Ctrl-J to exit edit mode and return to command mode. |
| I | Insert Text | Two parameters, first prompt string defines where insert starts in the current line. Pressing ENTER starts inserting at end of line. 
 Second prompt is the text to be inserted.  |
| J | Sys Number? | One parameter: "SYS number", number must be > 1 and be bound from JCL before run |
| K | New Text/Pre-insert? | One optional parameter (a stop word). Switches to edit?/pre-insert mode (lines are entered into the buffer before the current line). If STOP WORD was specified and typed in edit mode, it is written to the buffer and returns to command mode. Ctrl-J to exit edit mode and return to command mode. |
| L | Illegal parameter | No action/not supported? |
| M | Illegal parameter | No action/not supported? |
| N | Next Line | Writes current line to output and reads next line for input to become the current line. |
| O | Output | Asks the following: "Continuous forms?" (Answer Y or N), "Inserts?" (Answer Y or N), "Enter copies" (Answer with a number), "Enter starting page" (Answer with a number), "Console display?"  (Answer Y or N), "Wait?"  (Answer Y or N), "Align forms, type CR"  (Answer Y or N). It then prints out the currently opened file and scrolls past. This might be for printing on an external printer? |
| P | Print current line? | One parameter, show file up to entered string and move insert point |
| Q | Quit KOMPOZ | Does what it says on the tin |
| R | Nothing? | Does nothing? |
| S | Substitute | Gives a second prompt to enter word, gives a third prompt to enter word, somehow you can finish the substitution setup, then asks "Wait?" (Answer Y or N). Then says "Substitutions = 0" (or number of substitutions). Still unsure of actual operation. |
| T | Top | Rewind and re-read file, any changes are discarded) |
| U | File Number | Prints the file numbers: i.e "IN=SYS000, OUT=SYS001" |
| V | Illegal parameter | No action/not supported? |
| W | ??? | Copies some of the input buffer to the output buffer? |
| X | Save? | Swaps in and out files, reads+writes (remaining buffer?) |
| Y | Illegal parameter | No action/not supported? |
| Z | ??? | Seems to copy some? of input buffer to the output buffer (different from W though) |