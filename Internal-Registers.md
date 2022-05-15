The CPU6 contains a number of internal registers that are not directly accessible through user code.

| Register name    | Board designator(s)               | Device(s)  | Function                        | Input            | Output  | Load enable |
|------------------|-----------------------------------|------------|---------------------------------|------------------|---------|-------------|
| pipeline         | UM5, UL5, UK5, UJ5, UH5, UF5, UE5 | '377, '174 | Microword pipeline register(s)  | Microprogram ROM |         | N/A         |
| status_register  | UJ9                               | '378       | ALU internal flags              | ALU0, ALU1       |         | E7.2 (LD.SR\)       |