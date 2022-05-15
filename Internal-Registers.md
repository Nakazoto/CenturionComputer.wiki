# CPU6 Internal Registers

The CPU6 contains a number of internal registers that are under microprogram control. Most of these registers are not user accessible.

| Register name    | Board designator(s)               | Device(s)  | Function                        | Input            | Output       | Load enable |
|------------------|-----------------------------------|------------|---------------------------------|------------------|--------------|-------------|
| pipeline         | UM5, UL5, UK5, UJ5, UH5, UF5, UE5 | '377, '174 | Microword pipeline register(s)  | Microprogram ROM |              | N/A         |
| status_register  | UJ9                               | '378       | ALU internal flags              | ALU0, ALU1       |              | E7.2 (LD.SR)|
| addr_lo          | UB1, UC1                          | '669       | Bus address low byte            | addr_work_lo     | Address bus  | TBD         |
| addr_hi          | UB6, UC6                          | '669       | Bus address high byte           | addr_work_hi     | Address bus  | TBD         |
| addr_work_lo     | UB2, UC2                          | '669       | Work address low byte           | Addr bus/F/DP?   | addr_lo      | TBD         |
| addr_work_hi     | UB6, UC6                          | '669       | Work address high byte          | Addr bus/F/DP?   | addr_hi      | TBD         |
| RIR              | UC13                              | '377       | User register address           | BUS.F            | Reg. RAM addr| E6.2 (LOAD.RIR)|
| MXR              | UC9                               | '377       | User register value             | BUS.F            | Reg. RAM value| E6.1 (LOAD.MXR)|