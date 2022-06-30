# What is CCDP?
CCDP, or the **Centurion Computer Diagnostic Package**, is a collection of software routines that allow for easier diagnostic program creation, execution, and data collection. The design philosophy of CCDP is based off of the similarly named [XXDP for the PDP-11](https://gunkies.org/wiki/XXDP_diagnostic_package). Like its namesake, it is designed to be able to run on a minimally equipped or partially nonfunctional system. To reduce technical complexity, the CCDP kernel only makes use of instructions found in the original EE200. The minimum that CCDP needs to be able to run in its current configuration is about 8K of unbanked RAM and 2 functional serial ports. CCDP was written in assembly using Alan Cox’s Centurion build tools. SerialDir is written in .NET CORE C#.

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Software/CCDP/Images/CCDP_Prompt.jpg)

On a technical level, CCDP is loosely based on the CP/M operating system. While significant differences exist, the memory setup, file I/O, and terminal communication methods share close similarities. Like CP/M, CCDP only supports block operations on files, meaning that files are broken up into a series of 256 byte blocks, which can only be operated on one at a time. The way that programs are run is also very similar, with the executable format simply being a binary image that is loaded verbatim into a specific space in memory. For those familiar with CP/M, it can help to think of CCDP as simply a very cut down version of it.

One of the helpful features of CCDP is that it allows for a layer of abstraction between the diagnostic programs and the actual support hardware. This allows for the same tests to be run on many different system configurations, if that becomes necessary. At the current moment, the only devices that CCDP is aware of are the terminal I/O device, and the file system device. The current version of CCDP does not support more than one file system, though this may change in the future if there is any desire to turn CCDP into a “real” operating system. The current design goals for CCDP is to simply have a way to run programs for diagnostic, reverse engineering, and data archival purposes.

# The Memory Map
For those who are familiar with the CP/M operating system, this part is about to be very familiar. This is because CCDP and CP/M share almost the same memory map, with some minor differences for simplicity and the unique memory layout of the EE200 derivative machines.

The utilized memory is divided up into the following regions:
| High Memory | High Memory |
| ------------- | ------------- |
| Kernel | BASE - TOP |
| TPA | 0x0200 - BASE |
| Low Memory | 0x0100 - 0x01FF |
| Register File | 0x0000 - 0x00FF|
| **Low Memory** | **Low Memory** |
