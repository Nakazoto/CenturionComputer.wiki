# CDC Hawk Drive 

The [Control Data Corporation](https://en.wikipedia.org/wiki/Control_Data_Corporation) Model 9427H Hawk drive is an 14-inch disk drive that features one 5MB fixed platter and one 5MB removable platter. The Hawk drive is an absolute beast, weighing in at a very heavy 135 lbs., or 61 kg. However, when released, it featured some of the most massive data storage and fastest read and write times around. The Hawk Drive command cable can be daisy chained with other Hawk drives or Falcon drives and the [DSK1/DSK2 Controller Boards](https://github.com/Nakazoto/CenturionComputer/wiki/DSK-AUT-and-DSK-II-Boards) can support up to four drives. 

Here is a photo of the Hawk drive with most of the covers removed:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Hawk1.jpg)

When installed in the machine, it is very nice looking.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Computer.jpg)

# Connection Interface
The Hawk uses a 50-pin command and control cable that can daisy chain with up to four different drives. Here is the interface diagram from a brochure:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Interface.png)

However, the input output lines are a bit more in-depth than what is shown in the brochure diagram above. This spreadsheet shows the input and output lines in more detail and was taken directly from the CDC maintenance manual.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/IOLines.png)

# Data Arrangement
The Centurion organizes the data in a very specific way on the platter. Below is a diagram drawn from the memory of the amazing Ken Romaine that shows how exactly the magnetic flux of each sector is laid out.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/013j.png)

# The Control Boards
The Hawk Drive features a separate, dedicated card cage for the majority of the control circuitry on the machine. Not pictured below is the voice coil control board that sits atop the voice coil itself as well as the power supply control boards (I will get pictures of those and post them up one of these days). The five main control boards inside the card cage that plug into the passive backplane are the Read/Write, Servo, Control, Sector and Data boards. These are perspective distorted photographs and as such are not the highest quality. In the future I will take scans of each board for a more detailed and easier to see photo.

Read/Write Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/ReadWrite.jpg)

Servo Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/Servo.jpg)

Control Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/Control.jpg)

Sector Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/Sector.jpg)

Data Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/Data.jpg)

Interface Board:

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Control%20boards/Interface.jpg)

# Brochure

This an excerpt from a brochure for the 9427H Hawk Drive.

[View the full brochure here.](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/9427H_Mar74.pdf)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Brochure.jpg)

Here is one more excerpt from a different brochure for the 927H Hawk Drive.

[View the full brochure here.](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/CDC_9427H_Brochure_Feb79.pdf)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Brochure1.jpg)

# Additional Information
The full manual for the Hawk drive is available on Bitsavers, but has also been uploaded to this Github for archival purposes.

[Full Manual](https://github.com/Nakazoto/CenturionComputer/blob/main/Drives/Hawk%20Drive/Hawk_9427H_BP11_Oct80.pdf)