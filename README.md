# PulseRISC × PulseMatrix
### A RISC-V Processor with a Scalable 2D Systolic Matrix Accelerator

**From custom RTL to a physical ASIC layout.**

PulseRISC is a SystemVerilog-based RISC-V processor extended with custom instructions to control a dedicated matrix accelerator. Its companion, PulseMatrix, implements a parameterized 2D systolic architecture designed for matrix multiplication and data-reuse-driven computation.

The project brings together processor design, custom instruction integration, accelerator architecture, verification, synthesis, and physical implementation in an open-source RTL-to-GDSII workflow.

<img width="1538" height="1077" alt="image" src="https://github.com/user-attachments/assets/d31356f3-7a0a-449b-bc6c-7e1c7db82ccd" />

## Overview

Modern AI and graphics workloads rely heavily on matrix operations. PulseRISC explores how a processor can integrate a dedicated systolic accelerator to execute these operations efficiently.

The design combines:

- A RISC-V processor core.
- Custom accelerator instruction support.
- A scalable 2D systolic array supporting 2×2, 4×4, and 8×8 configurations.
- Operand storage and result management.
- An accelerator controller integrated into the processor execution flow.
- An RTL-to-GDSII implementation using an open-source ASIC toolchain.

## Architecture

### PulseRISC — Processor Core

The processor provides the instruction execution environment and communicates with the accelerator through custom instructions.

The custom instruction interface supports operations for:

| Instruction operation | Purpose |
|---|---|
| `PMCONFIG` | Configure matrix dimensions |
| `PMLOADA` | Load matrix A |
| `PMLOADB` | Load matrix B |
| `PMSTARTX` | Launch scalable accelerator |
| `PMWAIT` | Wait for accelerator completion |
| `PMREADX` | Read accelerator results |

The processor also retains a legacy 2×2 accelerator path.

### PulseMatrix — Scalable Accelerator

PulseMatrix uses a parameterized 2D systolic architecture with processing elements (PEs) arranged in a grid.

Key design concepts:

- Parallel multiply-accumulate operations.
- Structured operand movement between processing elements.
- Local data reuse.
- Controller-driven execution.
- Configurable 2×2, 4×4, and 8×8 array configurations.

The architecture is designed to make matrix computation scalable while maintaining a structured dataflow.

## Verification Results

The design has been tested at both accelerator and processor-integration levels.

| Verification suite | Result |
|---|---:|
| Standalone scalable accelerator | 90/90 passed |
| Control unit | 44/44 passed |
| Legacy CPU integration | 26/26 passed |
| Scalable CPU integration (2×2) | 24/24 passed |
| Scalable CPU integration (8×8) | 4/4 passed |

**All reported tests passed with zero mismatches.**

## RTL-to-GDSII Implementation

The project was taken through a complete physical-design flow using **LanEx and LibreLane 3.0.4**, targeting the SkyWater SKY130A platform with the `sky130_fd_sc_hd` standard-cell library.

The flow covered:

1. RTL linting
2. Synthesis
3. Floorplanning
4. Power distribution network generation
5. Placement
6. Clock-tree synthesis
7. Global and detailed routing
8. Design rule checking
9. Layout-versus-schematic verification
10. Timing and physical verification

### Final Physical-Design Verification

| Metric | Result |
|---|---:|
| Flow completion | 76/76 steps |
| Checks passed | 21 |
| RTL lint warnings | 0 |
| Setup slack | +5.092 ns |
| Hold slack | +0.110 ns |
| Setup violations | 0 |
| Hold violations | 0 |
| DRC errors | 0 |
| LVS | Match |
| Antenna violations | 0 |

**Final status: CLEAN**

The final run completed with zero RTL lint warnings. Timing checks passed across nine process, voltage, and temperature corners.

## Technology Stack

| Area | Tools / Technologies |
|---|---|
| RTL design | SystemVerilog |
| Processor architecture | RISC-V |
| RTL simulation | Icarus Verilog |
| RTL linting | Verilator |
| Waveform analysis | GTKWave |
| Synthesis | Yosys |
| Physical implementation | LibreLane |
| Physical verification | Magic, KLayout, Netgen |
| PDK | SkyWater SKY130A |
| Integration environment | LanEx |

## Repository Structure

```text
PulseRISC-PulseMatrix/
│
├── src/
│   ├── riscv_core.sv
│   ├── control_unit.sv
│   ├── register_file.sv
│   ├── instruction_memory.sv
│   ├── scalable_accelerator_controller.sv
│   ├── scalable_accelerator_storage.sv
│   └── ...
│
├── verify/
│   ├── tb_pulserisc_integration.sv
│   ├── tb_scalable_cpu_integration.sv
│   ├── tb_scalable_cpu_8x8.sv
│   └── ...
│
├── docs/
│   ├── architecture/
│   ├── verification/
│   └── physical_design/
│
├── results/
│   ├── simulation/
│   ├── timing/
│   ├── area/
│   └── layout/
│
├── README.md
├── LICENSE
└── .gitignore
```
## Project Highlights

- Processor–accelerator co-design.
- Custom instruction-set extension.
- Parameterized systolic array architecture.
- Multiple accelerator configurations.
- Dedicated operand storage and control logic.
- Simulation-based verification.
- Complete open-source RTL-to-GDSII implementation.
- Clean final lint and physical verification results.

## Future Work

- Expand processor-level verification across all supported matrix sizes.
- Explore accelerator performance and throughput.
- Evaluate area and power trade-offs across configurations.
- Optimize data movement and memory organization.
- Explore further architectural scaling.

## Conclusion

PulseRISC × PulseMatrix demonstrates the integration of a RISC-V processor with a scalable 2D systolic matrix accelerator, bringing together custom instruction design, parallel computation, RTL verification, and physical implementation.

From developing the RTL architecture to completing simulation, synthesis, physical design, and final verification, this project represents an end-to-end exploration of digital hardware design using open-source tools.

With all reported verification tests passing and a clean final RTL-to-GDSII flow, PulseRISC × PulseMatrix establishes a foundation for further exploration of scalable hardware acceleration and processor–accelerator co-design.
