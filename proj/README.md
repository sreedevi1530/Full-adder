# Full Adder using Verilog

## Overview

A Full Adder is a combinational logic circuit that adds three binary inputs:

- A
- B
- Cin (Carry Input)

It produces:

- Sum
- Cout (Carry Output)

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|

## Boolean Equations

Sum = A ^ B ^ Cin

Cout = (A & B) | (B & Cin) | (A & Cin)

## Files

- full_adder.v → Verilog design
- full_adder_tb.v → Testbench
- simulation_output.png → Simulation waveform
- README.md → Documentation

## Software Used

- ModelSim
- Vivado
- Icarus Verilog + GTKWave

## Simulation

Compile:

```bash
iverilog -o fulladder full_adder.v full_adder_tb.v
```

Run:

```bash
vvp fulladder
```

Open waveform:

```bash
gtkwave full_adder.vcd
```

## Author

Your Name