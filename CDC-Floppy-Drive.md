# CDC Floppy Drive 

The [Control Data Corporation](https://en.wikipedia.org/wiki/Control_Data_Corporation) Model 9400 Flexible Disk Drive is an eight-inch floppy drive that supports single sided, single density or double density floppies. However, currently, we believe the Centurion uses single density formatting. It is important to note that there are three different versions of CDC made, 8" floppy drives. The model shown here is the 9400, but we believe that the Centurion was originally built with either the CDC 9404 or CDC 9406 in mind as the floppy cable pinouts do vary. The command cable is shared with the [CDC Finch Drive](https://github.com/Nakazoto/CenturionComputer/wiki/CDC-Finch-Drive), and up to four drives can be daisy chained and controlled from the same [FFC Controller Board](https://github.com/Nakazoto/CenturionComputer/wiki/FFC-Board). 

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/Floppies.jpg)

# Connection Interface
The pinout for the FFC command cable and the CDC 9400 Floppy Drive unfortunately do not match, requiring an adapter board or custom cable to be made. Here is a spreadsheet showing the Finch/FFC pinout on the left, the Floppy pinout in the center, and where the floppies will need to be routed to on the FFC board on the right.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/Cabling.png)

# The Control Board
The Floppy drives pictured above are the CDC Model 9400, were purchased from eBay and restored to mostly working order. The schematics for the control board are included in the manual (linked below), however for confirmation, as well as archival purposes, I took a high resolution scan of the control board when I had it off during troubleshooting.

Right click and "Save As..." or "Open Image in New Tab" for full resolution.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/ControlBoard_Fr.jpg)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/ControlBoard_Rr.jpg)

The 9404 and 9046 model Floppy Drives can be distinguished by their very different PCBs. Here are the three PCBs compared against each other:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/BoardDifferences.png)

# Brochure

This brochure is for the 9400 model Flexible Disk Drive.

[View the full brochure here.](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/CDC_OEM_Products_Catalog_Nov75.pdf)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/Advertisement.jpg)

# Additional Information
The full manual for the Floppy is available on Bitsavers, but has also been uploaded to this Github for archival purposes. 

[Full Manual](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Floppy/77834769Y_Flexible_Disk_Drive_Description_May79.pdf)