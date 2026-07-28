# SPI Protocol using SystemVerilog and UVM

## Overview

This project focuses on the design and verification of the SPI (Serial Peripheral Interface) protocol using SystemVerilog and the Universal Verification Methodology (UVM). The objective is to develop an SPI slave module, create a UVM-based verification environment, and validate SPI communication through simulation and waveform analysis.

---

## Objectives

- Understand the working of the SPI protocol.
- Design an SPI Slave module using SystemVerilog.
- Implement serial data transmission using shift registers.
- Develop a UVM-based verification environment.
- Simulate and verify SPI communication.
- Analyze waveform results to validate correct data transfer.

---

## Features

- SPI Slave implementation in SystemVerilog.
- UVM testbench including:
  - Sequence
  - Sequencer
  - Driver
  - Monitor
  - Scoreboard
- Serial communication using:
  - MOSI (Master Out Slave In)
  - MISO (Master In Slave Out)
  - SCLK (Serial Clock)
  - CS (Chip Select)
- Functional verification using waveform analysis.

---

## Project Structure

```
SPI/
│── spi_if.sv          # SPI Interface
│── spi_slave.sv       # SPI Slave Module
│── sequence.sv
│── sequencer.sv
│── driver.sv
│── monitor.sv
│── scoreboard.sv
│── environment.sv
│── test.sv
│── top.sv
```

---

## Tools Used

- SystemVerilog
- Universal Verification Methodology (UVM)
- Vivado Simulator
- EDA Playground

---

## Verification Flow

1. Generate SPI transactions.
2. Drive transactions to the DUT.
3. Monitor MOSI, MISO, SCLK, and CS signals.
4. Compare expected and actual data using the scoreboard.
5. Verify successful communication through waveform analysis.

---

## Results

Simulation results verified:

- Correct SPI clock generation.
- Proper Chip Select operation.
- Accurate serial data transfer through MOSI.
- Correct data reception by the SPI Slave.
- Successful byte transfer indicated by `rx_valid`.

---

## Applications

- Embedded Systems
- Microcontroller Communication
- Sensor Interfacing
- FPGA and ASIC Design
- SPI-based Peripheral Communication

---

## Learning Outcomes

- SystemVerilog programming
- UVM Verification Methodology
- SPI Protocol
- RTL Design
- Functional Verification
- Waveform Debugging

---

## Team Members

- Angirekula Kavyanjali
- Dasari Lahari
- Maddula Sravya
