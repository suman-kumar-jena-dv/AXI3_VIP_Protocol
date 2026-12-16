# AXI3 Verification IP (VIP) — SystemVerilog and UVM

## Project Overview

This project implements a reusable AMBA AXI3 Verification IP (VIP) using SystemVerilog and UVM.

The VIP is developed to verify AXI3 protocol transactions through structured master and slave agents, constrained-random stimulus generation, protocol checking, and functional coverage.

## AXI3 Protocol Overview

The AXI3 protocol consists of five independent channels:

- **AW:** Write Address Channel
- **W:** Write Data Channel
- **B:** Write Response Channel
- **AR:** Read Address Channel
- **R:** Read Data Channel

The verification environment focuses on checking protocol behavior and transaction handling across these channels.

## Project Structure

AXI3_VIP_Protocol/
│
├── master_agent/   # AXI3 master agent components
├── slave_agent/    # AXI3 slave agent components
├── rtl/
│   └── axi_if.sv   # AXI3 interface
├── tb/             # Verification environment and scoreboard
├── test/           # Test cases and test package
├── sim/
│   └── Makefile    # Simulation and regression setup
│
└── README.md

## Verification Environment

The project uses SystemVerilog and UVM to develop reusable verification components.

Key components include:

- AXI3 master agent
- AXI3 slave agent
- Driver
- Monitor
- Sequencer
- Transaction and sequence components
- Scoreboard
- Constrained-random stimulus generation

## Key Verification Features

- Implementation of five independent AXI3 channels.
- Transaction handling using five queues.
- Synchronization and transaction management using eight semaphores.
- Constrained-random stimulus generation.
- Functional coverage collection.
- SystemVerilog Assertions (SVA).
- Regression-based verification and waveform debugging.

## Verification Scenarios

The VIP covers important AXI3 protocol scenarios, including:

- VALID and READY handshake mechanisms.
- Single-beat and multiple-beat read/write transactions.
- FIXED, INCR, and WRAP burst transactions.
- Outstanding transaction handling.
- 4KB address boundary considerations.
- Write and read data-channel behavior.
- Response-channel checking.

## Functional Coverage

The project achieved 95% functional coverage through coverage-driven verification.

Coverage was used to evaluate the implemented AXI3 transaction scenarios and identify verification gaps.

## Tools and Technologies

- Verilog
- SystemVerilog
- Universal Verification Methodology (UVM)
- SystemVerilog Assertions (SVA)
- Synopsys VCS
- Synopsys Verdi
- QuestaSim
- Linux command-line environment
- Makefile

## Author

  Suman Kumar Jena

- GitHub: [suman-kumar-jena-dv](https://github.com/suman-kumar-jena-dv)
