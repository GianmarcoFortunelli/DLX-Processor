# DLX Processor Portfolio

This repository presents the design and development of a 32-bit DLX microprocessor implemented in VHDL for the *Microelectronic Systems* course at Politecnico di Torino.

The project covers the full design flow, from RTL modelling to logic synthesis and physical design. The processor follows a five-stage pipelined architecture and extends the baseline DLX model with additional architectural features aimed at improving efficiency and realism.

## Project Summary

The processor is based on a 5-stage pipeline:

- Instruction Fetch (IF)
- Instruction Decode (ID)
- Execute (EX)
- Memory Access (MEM)
- Write-Back (WB)

The architecture includes:

- a hardwired Control Unit
- a custom Datapath
- hazard detection and forwarding support
- a Branch Target Buffer (BTB) for dynamic branch prediction
- a windowed Register File for efficient context switching
- extended DLX-pro instruction support
- an optimized ALU designed to reduce critical-path delay

## Main Design Areas

### RTL Design
The processor was developed as a hierarchical VHDL design, with modular components for the Control Unit, Datapath, IRAM, DRAM, Hazard Detection Unit, BTB, and Register File.

### Architectural Extensions
Compared to a baseline DLX implementation, the project introduces:
- branch prediction through a BTB
- a windowed register file
- extended arithmetic, memory, and control-flow instructions
- word-indexed control-flow support in the toolchain

### Synthesis and Physical Design
The work also includes:
- logic synthesis
- timing, area, and power evaluation
- placement and routing
- post-route analysis

## Repository Content

- `DLX_Processor_Report.pdf` — full technical report of the project

## Authors

- Gianmarco Fortunelli
- Francesca Di Giuseppe
- Mattia Cesaraccio

## Note

The source code is not publicly available for academic reasons.
It can be shared upon request for evaluation or recruiting purposes.