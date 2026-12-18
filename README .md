# RISC-V Chip Design Learning Journey

A structured, hands-on learning repository documenting my progress in RISC-V processor architecture, RISC-V assembly programming, ABI conventions, toolchain usage, simulation, and basic verification.

The repository combines day-wise workshop notes with practical lab work, terminal outputs, diagrams, useful references, and reusable commands.

## Learning roadmap

| Day | Topic | Coverage | Documentation |
|---|---|---|---|
| Day 1 | Introduction to RISC-V ISA and fundamentals | ISA basics, application-to-hardware flow, C program execution, GCC compilation, disassembly, Spike simulation, integer representation | [Open Day 1 README](https://github.com/venugogu6109-spec/riscv-chip-design-learning/blob/main/Module%201/Day-01-Introduction-to-RISC-V-ISA/README.md) |
| Day 2 | ABI and Basic Verification | ABI fundamentals, function-call conventions, register usage, and introductory verification concepts 
| Day 2 | ABI and Basic Verification | ABI fundamentals, function-call conventions, register usage, and introductory verification concepts | [Open Day 2 README](./Module%202/Day-02-ABI-and-Basic-Verification/README.md) |
(https://github.com/venugogu6109-spec/riscv-chip-design-learning/blob/main/Module%202/Day-02-ABI-and-Basic-Verification/README.md)](https://github.com/venugogu6109-spec/riscv-chip-design-learning/blob/main/Module%202/Day-02-ABI-and-Basic-Verification/README.md) |

## Repository structure

```text
riscv-chip-design-learning/
├── README.md
├── Day-01/
│   ├── README.md
│   └── images/
├── Day-02-ABI-and-Basic-Verification/
│   └── README.md
└── resources/
    ├── RISC-V-References/
    ├── Toolchain-Commands/
    └── Learning-Notes/
```

## Quick access

- [Day 1 – Introduction to RISC-V ISA](Day-01/README.md)
- [Day 2 – ABI and Basic Verification](Day-02-ABI-and-Basic-Verification/README.md)
- [RISC-V references](resources/RISC-V-References/README.md)
- [Toolchain commands](resources/Toolchain-Commands/README.md)
- [Learning notes](resources/Learning-Notes/README.md)

## Main tools and technologies

- RISC-V GNU Compiler Toolchain
- RISC-V assembly language
- Spike RISC-V ISA simulator
- `objdump` for disassembly
- Linux command line
- Verilog / RTL concepts
- Git and GitHub for version control and documentation

## How to use this repository

1. Start with the Day 1 README and follow the concepts in order.
2. Open the Day 2 README to study ABI and verification topics.
3. Refer to the resources folder for official documentation and commonly used commands.
4. Use the included images and terminal examples alongside the explanations.

## Learning goals

- Understand the RISC-V ISA and its role in processor design.
- Follow the path from C source code to RISC-V machine instructions.
- Read and understand RISC-V assembly and disassembled output.
- Understand integer data representation and ABI conventions.
- Build confidence with simulation, debugging, and basic verification workflows.

## Progress

This repository will be updated as I complete additional workshop sessions, experiments, and practical assignments.

---

*Documenting concepts, commands, experiments, and lessons learned while exploring RISC-V chip design.*
