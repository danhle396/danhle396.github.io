---
permalink: /projects/
title: "Projects"
author_profile: true
---

## Wearable Fall Detection with a 1D-CNN Accelerator on FPGA (2026)

Team of 5. <b>2ND RUNNER-UP</b>, FPGA & MCU Design Competition, Central Vietnam.

- Battery-powered, chest-worn fall detector (IMU → Cortex-M0 → ESP32 → FPGA) with buzzer and web alerts.
- INT8 1D-CNN accelerator in Verilog without vendor AI IP: 5.15 ms per inference on board, about 18× faster than the same network on the Cortex-M0.
- SPI slave interface with packet parsing, CRC-16 checking and a block RAM input buffer.
- Uses 8% logic, 8/46 BSRAM and 2.25/24 DSP blocks of a Gowin GW2A-18C; meets timing at 50 MHz (Fmax 111 MHz).
- RTL verified bit-exact against a software golden model, including post-P&R simulation; on hardware, matched it on 500/500 dataset windows.
- 0.983 macro-F1 on a public head-mounted IMU dataset (leave-one-subject-out, 11 subjects).

<b>Keywords</b>: Verilog, C, Python, Gowin EDA, CNN accelerator, SPI

## RISC-V RV32IMC SoC with a 5-Stage Pipeline and Branch Prediction (2026)

Individual course project (Design Project 1, VKU). Source code: [github.com/danhle396/doanthietke](https://github.com/danhle396/doanthietke)

- RV32IMC core in SystemVerilog: 5-stage pipeline with forwarding, hazard detection, precise exceptions and interrupts.
- Configurable branch prediction (static, BHT, BHT + BTB): BHT + BTB lowers the geometric-mean CPI over 9 benchmarks from 1.32 to 1.10.
- SoC with a Wishbone B4 interconnect, an APB4 bridge, and UART, SPI master, timer, GPIO and interrupt controller peripherals.
- Verified with 14 self-checking unit testbenches, riscv-tests on 7 configurations and lock-step co-simulation against Spike (1.6 million instructions matched on the full RV32IMC configuration); 99.8% line coverage on the core RTL.
- Runs at 24 MHz on an Altera DE2 board (Cyclone II): 37% logic elements, Fmax 36.3 MHz; output of 15 firmware programs on the board checked against RTL simulation.
- Core taken through RTL-to-GDSII with OpenLane on sky130A: 0 DRC and LVS errors, 0.94 mm² die, Fmax 67.7 MHz at the typical corner (34.6 MHz at the slow corner). Academic layout, not tape-out ready.

<b>Keywords</b>: SystemVerilog, C, Python, RISC-V, Wishbone, APB, Verilator, Spike, Quartus, OpenLane
