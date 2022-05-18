Overview page for CPU6 Microarchitecture

The Centurion CPU6 is a [microcoded](https://en.wikipedia.org/wiki/Microcode) architecture. It uses two Am2909s and one Am2911 microcode sequencers to form an 11-bit microcode address. That address drives seven 1kB EPROMs to produce a 56-bit [microword](https://github.com/Nakazoto/CenturionComputer/wiki/Microcode). The microword drives the inputs of a pipeline register. The pipeline register produces register/bus enables, Am2901 ALUs control signals, sequencer multiplexer signals, sequencer next address, and an 8-bit constant.

Below is a diagram of the CPU6 data path with enable signals. The enable signals are all generated from the microsequencer pipeline register under microprogram control.

![image](https://user-images.githubusercontent.com/1509544/168951150-cb05eb28-c9ac-467a-8246-efe346aa30cc.png)
