# Emulators and Simulations
There are many different emulations and HDL simulations being developed by several different people. If you have one you are working and want to add it to the list, contact me with information about it and we'll get it in here!

# Draco's Web Based Emulator
This one is super cool because it's web-based, which means you can literally go to [this site right here](http://centurion.dragonsguild.net/) and start playing with it immediately! Currently the website is on the Auxiliary Tests, which all run and pass exactly as they should, but Draco is hoping to build more of the DIAG tests, including TOS.

Click this [link for more information](https://github.com/DracoDrake/CenturionJS) as well the source files to build the emulator yourself.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Emulators/Draco/DracoEmu_s1.jpg)

# Msiddalingaiah's HDL Simulation
Msiddalingaiah has been working on a verilog simulation of the CPU6 and they are getting very close indeed! So far, they have managed to get the simulation to load registers, execute basic math functions as well as some basic control function like NOP and DLY. 

Click this [link for more information](https://github.com/msiddalingaiah/Centurion).

![](https://github.com/msiddalingaiah/Centurion/blob/main/images/NOP_DLY.png)

To quote:
The [Verilog](https://en.wikipedia.org/wiki/Verilog) implementation has been tested with [Icarus Verilog](http://iverilog.icarus.com/), specifically, [Icarus Verilog for Windows](https://bleyer.org/icarus/).[Project IceStorm](https://clifford.at/icestorm) open source tools were used for synthesis. Below is the very first program running on an [Alchitry Cu](https://alchitry.com/boards/cu) board with a [Lattice iCE40 HX8K](https://www.latticesemi.com/iCE40) FPGA:

ff02 80 00    // LDAL #00
ff04 01       // NOP
ff05 a1 5c 00 // STAL #5c00 (LEDPanel)
ff08 20 00    // INR AL, 1
ff0a 0e       // DLY 4.55 ms
ff0b 0e       // DLY 4.55 ms
ff0c 0e       // DLY 4.55 ms
ff0d 0e       // DLY 4.55 ms
ff0e 71 ff 05 // JMP #ff05

This is known to work on WSL Ubuntu running on Windows 11. USB support requires [usbipd](https://devblogs.microsoft.com/commandline/connecting-usb-devices-to-wsl) for device programming in WSL. To connect a USB device to WSL Ubuntu, the following commands must be executed from an administrator command prompt on Windows:

usbipd wsl list

usbipd wsl attach --busid <busid>

Where busid is appropriate USB bus ID from the wsl list command above. The device should appear in WSL Ubuntu using lsusb.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Emulators/Oppo/Centurion1.gif)
