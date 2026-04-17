# DLX Microprocessor Portfolio

A portfolio repository for a **32-bit DLX microprocessor** developed in **VHDL**, covering the full path from **RTL design** to **synthesis** and **physical implementation**.

## 🚀 Overview

This project explores the design of a **5-stage pipelined DLX processor**, built as a modular **VHDL system** and extended beyond the baseline architecture with features aimed at improving execution efficiency and architectural completeness.

The implementation includes both the processor core and the supporting design flow, from **architectural modelling** and **simulation** to **logic synthesis** and **post-route evaluation**.

## 🔍 What is inside this project

- **32-bit DLX architecture**
- **5-stage pipeline:** IF, ID, EX, MEM, WB
- **Hardwired Control Unit**
- **Custom Datapath**
- **Hazard detection and forwarding logic**
- **Branch Target Buffer (BTB)**
- **Windowed Register File**
- **Extended DLX-pro instruction support**
- **Optimized ALU** for critical-path reduction
- **RTL, synthesis, and physical-design evaluation**

## 🧠 Notable design choices

Rather than remaining a basic DLX implementation, the project introduces a set of architectural choices that make the design more interesting from both a hardware and portfolio perspective:

- **Dynamic branch prediction** through a **BTB**
- Support for efficient **context switching** through a **windowed register file**
- An **extended instruction set** beyond the DLX-basic subset
- A **word-indexed control-flow model** aligned with the custom toolchain
- An **end-to-end methodology** from design entry to layout results


## 📁 Repository content

- **`DLX_Processor_Report.pdf`** — full technical report of the project

## 📄 Documentation

The complete report includes:

- **Architectural overview**
- **RTL design** of the Control Unit and Datapath
- **Hazard** and **branch-management** strategy
- **Synthesis methodology**
- **Timing, area, and power evaluation**
- **Physical-design results**

👉 [**Open the report**](./DLX_Processor_Report.pdf)

## 🔒 Source code availability

The source code is **not publicly available** for academic reasons.  
It can be shared upon request for **recruiting purposes**.