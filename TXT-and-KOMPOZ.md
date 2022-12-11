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
| D | Illegal parameter | One parameter, scans for it in the current line or "equality not found" |
| E | End of File | Writes to IO file? Can be used to delete contents in the file |
| F | Find | Find Y/N prompt, Y takes parameter |
| G | Illegal parameter | No action/not supported? |
| H | ??? | One optional parameter (a stop word). "TAB=/" number parameter (>=0 ?) (amount of indent). "TAB CHARACTER=/" 1 optional char (newline for none). Switches to edit mode. If STOP WORD was specified and typed in edit mode, it is written to the buffer and returns to command mode, if TAB CHARACTER is pressed while in edit mode, writes TAB number of spaces instead. Ctrl-J to exit edit mode and return to command mode. |
| I | ??? | One parameter, string that must be in the current line (else ends), 1 parameter to replace with? Also seems to write the entire file to the output buffer! |
| J | Sys Number? | One parameter: "SYS number", number must be > 1 and be bound from JCL before run |
| K | New Text/Pre-insert? | One optional parameter (a stop word). Switches to edit?/pre-insert mode (lines are entered into the buffer before the current line). If STOP WORD was specified and typed in edit mode, it is written to the buffer and returns to command mode. Ctrl-J to exit edit mode and return to command mode. |
| L | Illegal parameter | No action/not supported? |
| M | Illegal parameter | No action/not supported? |
| N | Illegal parameter | No action/not supported? |
| O | Illegal parameter | No action/not supported? |
| P | Illegal parameter | No action/not supported? |
| Q | Illegal parameter | No action/not supported? |
| R | Illegal parameter | No action/not supported? |
| S | Illegal parameter | No action/not supported? |
| T | Illegal parameter | No action/not supported? |
| U | Illegal parameter | No action/not supported? |
| V | Illegal parameter | No action/not supported? |
| W | Illegal parameter | No action/not supported? |
| X | Illegal parameter | No action/not supported? |
| Y | Illegal parameter | No action/not supported? |
| Z | Illegal parameter | No action/not supported? |
