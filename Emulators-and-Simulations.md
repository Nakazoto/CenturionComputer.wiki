# Emulators and Simulations
There are many different emulations and HDL simulations being developed by several different people. If you have one you are working and want to add it to the list, contact me with information about it and we'll get it in here!

# Msiddalingaiah's HDL Simulation
Msiddalingaiah has been working on a verilog simulation of the CPU6 and they are getting very close indeed! So far, they have managed to get the simulation to load registers, execute basic math functions as well as some basic control function like NOP and DLY. 

Click this [link for more information](https://github.com/msiddalingaiah/Centurion).

![](https://github.com/msiddalingaiah/Centurion/blob/main/images/NOP_DLY.png)

To quote:
The [Verilog](https://en.wikipedia.org/wiki/Verilog) implementation has been tested with [Icarus Verilog](http://iverilog.icarus.com/), specifically, [Icarus Verilog for Windows](https://bleyer.org/icarus/).

The build process is straightforward:

`cd Verilog`

`iverilog -o CPU6TestBench CPU6TestBench.v`

`vvp CPU6TestBench`

The simulation output is saved in the Verilog/vcd directory. It can be viewed using [GTK Wave](http://gtkwave.sourceforge.net/).


