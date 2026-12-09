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

## Wearable Fall-Detection Device (Student Research, 2026-2027)

A wearable device that detects falls and raises a local and Wi-Fi alert.

- Gowin GW1NSR-LV4C SoC (hard ARM Cortex-M3 + FPGA fabric) on the KIWI 4K board.
- MPU6050 inertial sensor over I²C, buzzer alarm, Wi-Fi alert through an ESP AT modem.
- Firmware in C, custom logic in Verilog with simulation testbenches.
- Two-layer carrier PCB designed in KiCad.

<b>Status</b>: RTL and firmware verified in simulation and emulation; board testing pending.

<b>Keywords</b>: Verilog, C, Gowin EDA, Icarus Verilog, KiCad

## 64-bit APB Timer IP Core with Interrupt

Designed and verified a 64-bit APB Timer IP core with interrupt.

- Implemented an APB slave register map (12-bit address, 4 KB space) with control/status registers.
- Built a 64-bit count-up timer with a programmable divider (up to 256).
- Added compare-match interrupt generation with a maskable interrupt.
- Supported advanced features including debug halt/resume, wait-state insertion and byte access.

<b>Keywords</b>: Verilog, SystemVerilog, AMBA APB, self-checking testbench
