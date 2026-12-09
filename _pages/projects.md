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
