# FPGA-Based Smart Parking Availability and Entry Controller

## Overview

A Verilog-based RTL project that monitors four parking slots and manages vehicle entry and exit requests.

## Features

- Four parking slots
- Priority-based slot allocation
- Entry grant control
- Parking availability monitoring
- Exit handling
- Available slot counting
- RTL simulation and verification

## Priority

The controller allocates the first available slot:

S1 → S2 → S3 → S4

## Tools Used

- Verilog HDL
- Icarus Verilog
- EDA Playground
- EPWave

## Verification

The design was tested using a Verilog testbench and verified using waveform analysis in EPWave.

## Files

- `design.sv` — RTL design
- `testbench.sv` — Testbench
- `README.md` — Project documentation