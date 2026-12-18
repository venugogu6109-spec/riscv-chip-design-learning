# Day 01 – Introduction to RISC-V ISA

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-RISC--V-blue?style=for-the-badge" alt="RISC-V Architecture" />
  <img src="https://img.shields.io/badge/ISA-RV64I-green?style=for-the-badge" alt="RV64I" />
  <img src="https://img.shields.io/badge/Training-Core%20Chip%20Design-orange?style=for-the-badge" alt="Core Chip Design Training" />
</p>

## Overview

Day 01 focused on understanding the fundamentals of **RISC-V (Reduced Instruction Set Computer – Five)**, an open and extensible Instruction Set Architecture (ISA).

The training introduced the relationship between software and hardware, the role of an ISA, RISC-V register organization, instruction formats, memory operations, integer representation, and the process of compiling and simulating RISC-V programs.

The main objective was to understand how a high-level C program is translated into RISC-V machine instructions and how a processor executes those instructions using registers and memory.

This repository documents my learning journey, classroom concepts, practical lab exercises, commands, observations, and technical understanding from the RISC-V Core Training Program.

---

## Learning Objectives

By completing Day 01, I aimed to understand:

- Fundamentals of computer architecture and RISC-V ISA.
- The role of ISA in communication between software and hardware.
- The application-to-hardware execution flow.
- RISC-V RV64I architecture and its basic instruction set.
- Compilation of C programs using the RISC-V GCC toolchain.
- Assembly code generation and disassembly.
- RISC-V program execution and debugging using Spike.
- Binary, decimal, and hexadecimal number representations.
- Signed and unsigned integer representation.
- Two's complement representation and integer limits.
- Memory organization and doubleword allocation.
- Load, store, and arithmetic instructions.
- RISC-V register organization and ABI naming conventions.

---

## Day 01 – Topics Covered

### SK1 – RISC-V ISA Fundamentals

**Concepts covered:**

- Introduction to computer architecture.
- Introduction to RISC-V and its open ISA philosophy.
- Understanding ISA and its importance.
- Relationship between application software, compiler, assembly language, and hardware.
- Introduction to RISC-V base integer instruction sets.
- Understanding RV32 and RV64 architectures.
- Basic processor and register concepts.

**Key learning:** Understood how an ISA acts as an interface between software and processor hardware and how RISC-V instructions define the operations performed by a processor.

### SK2 – C Program Compilation and RISC-V Simulation

**Practical exercises:**

- Writing a C program to calculate the sum of numbers from 1 to N.
- Compiling a C program using the RISC-V GCC cross-compiler.
- Understanding the compilation process.
- Generating RISC-V assembly and object-code disassembly.
- Observing how C statements are translated into RISC-V instructions.
- Executing RISC-V programs using Spike.
- Understanding basic simulation and debugging.

**Tools used:**

- RISC-V GCC Toolchain
- Spike RISC-V ISA Simulator
- GNU utilities for assembly and disassembly

**Key learning:** Understood the software-to-hardware execution flow, from writing a C program to generating machine code and executing it in a RISC-V instruction-set simulator.

### SK3 – Integer Representation and Memory Fundamentals

**Concepts covered:**

- Binary and decimal number systems.
- Signed and unsigned integers.
- Two's complement representation.
- Integer limits and data-width calculations.
- 8-bit, 32-bit, and 64-bit data representation.
- Memory allocation and doubleword organization.
- Load, store, and arithmetic instructions.
- Understanding how registers interact with memory.

**Instructions studied:**

| Instruction | Purpose |
|---|---|
| `ld` | Load a 64-bit doubleword from memory |
| `sd` | Store a 64-bit doubleword into memory |
| `add` | Add two register values |
| `addi` | Add an immediate value to a register |

**Key learning:** Learned how numerical values are represented in binary, how data is organized in memory, and how RISC-V instructions access and process data.

### Additional Register and ABI Concepts

- Understanding the 32 general-purpose integer registers (`x0`–`x31`).
- Understanding 64-bit register width in RV64.
- Register fields: `rd`, `rs1`, and `rs2`.
- Instruction formats: I-type, R-type, and S-type.
- Application Binary Interface (ABI).
- ABI register names such as `zero`, `ra`, `sp`, `a0`, `t0`, and `s0`.
- Caller-saved and callee-saved register conventions.
- Introduction to stack pointer and function argument registers.

**Key learning:** Understood how registers are identified in machine instructions and how ABI conventions help functions communicate and preserve register values.

---

## Practical Work and Experiments

| Experiment | Practical understanding |
|---|---|
| C program – Sum of 1 to N | Basic program logic and execution |
| RISC-V GCC compilation | Cross-compilation |
| Assembly generation | C-to-assembly translation |
| Disassembly | Understanding machine instructions |
| Spike simulation | RISC-V program execution |
| Integer representation | Signed and unsigned values |
| Memory allocation | Byte and doubleword organization |
| Load, add, and store | Register-memory operations |
| Register and ABI study | Register roles and calling conventions |

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| RISC-V GCC | Compiling C programs for RISC-V |
| Spike | RISC-V ISA simulation |
| GNU Disassembler | Inspecting generated instructions |
| C Programming | Writing programs for compilation experiments |
| RISC-V Assembly | Understanding processor instructions |
| Linux / Terminal Environment | Running compilation and simulation commands |

---

## Key Technical Takeaways

1. RISC-V is an open and extensible Instruction Set Architecture.
2. The ISA defines the instructions supported by a processor.
3. RV64I provides a 64-bit base integer architecture.
4. The compiler translates high-level programs into instructions understood by the processor.
5. A 64-bit register can hold 64 bits of information.
6. RV64 provides 32 general-purpose integer registers.
7. Five bits are sufficient to identify 32 registers.
8. Memory is byte-addressable, and a doubleword contains 8 bytes.
9. Load and store instructions transfer data between memory and registers.
10. ABI conventions define standard register usage during function calls.

---

## Learning Outcomes

After completing Day 01, I developed a foundational understanding of:

- RISC-V ISA fundamentals and processor architecture.
- The relationship between software, compiler, ISA, and hardware.
- C compilation into RISC-V assembly and machine code.
- Basic RISC-V simulation using Spike.
- Integer representation and memory organization.
- RISC-V instruction formats and register operations.
- Register naming conventions and ABI fundamentals.

This foundation will help me progress toward understanding RISC-V RTL design, processor microarchitecture, instruction execution, and digital hardware implementation.

---

## Repository Structure

```text
Day-01-Introduction-to-RISC-V-ISA/
│
├── README.md
│
├── SK1-RISC-V-ISA-Fundamentals/
│   ├── README.md
│   └── images/
│
├── SK2-RISC-V-Compilation-and-Simulation/
│   ├── README.md
│   └── images/
│
└── SK3-RISC-V-Integer-Representation-and-Memory/
    ├── README.md
    └── images/
```

Each section contains detailed explanations, classroom reference images, practical exercises, and learning notes.

---

## Conclusion

Day 01 provided a strong foundation in RISC-V architecture and its instruction set. I learned how software instructions are translated into machine code, how the processor uses registers and memory, and how basic RISC-V instructions operate.

The practical compilation and simulation exercises helped connect theoretical concepts with actual processor instruction execution.

**My next learning goal is to build on these fundamentals and explore RISC-V processor design, RTL implementation, and hardware-level execution.**

---

<p align="center">
  <b>Learning • Practicing • Building • Exploring RISC-V</b>
</p>
