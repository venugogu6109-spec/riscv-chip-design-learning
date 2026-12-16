# RISC-V Processor Design & Architecture
### Anurag Institute Chip Design Program | Hands-on Learning Portfolio

**Exploring RISC-V architecture through concepts, compiler toolchains, assembly programming and processor verification.**

---

## 01. About This Repository

This repository is my technical learning portfolio documenting my journey through the **Anurag Institute Chip Design Program – RISC-V**.

The focus is to understand how software instructions are translated into processor operations, how the RISC-V architecture works internally, and how processor functionality can be explored through practical experiments and verification.

Rather than collecting only theoretical notes, this repository connects every learning concept with programming exercises, toolchain experiments, assembly-level analysis and simulation results.

## 02. Learning Roadmap

The training journey is organized into two major learning phases.

### Phase 1 — RISC-V ISA & Software Toolchain

**RV Day 1 | Introduction to RISC-V ISA and GNU Compiler Toolchain**

Understanding the foundation of the RISC-V architecture and exploring the software-to-hardware execution flow.

| Session | Learning Area | Practical Focus |
|---|---|---|
| RV-D1SK1 | RISC-V Fundamentals | Architecture, applications and course overview |
| RV-D1SK2 | Software Toolchain | C programming, GCC compilation, disassembly and Spike simulation |
| RV-D1SK3 | Integer Representation | 64-bit signed and unsigned number systems |

**Key concepts explored:**
- Introduction to RISC-V Instruction Set Architecture.
- Relationship between applications and hardware.
- RISC-V GNU compiler toolchain.
- C program compilation and assembly generation.
- Disassembly and instruction analysis.
- Spike instruction-set simulation and debugging.
- 64-bit signed and unsigned integer representation.

### Phase 2 — ABI & Processor Verification

**RV Day 2 | Introduction to ABI and Basic Verification Flow**

Understanding the interface between software and processor architecture, followed by introductory verification exercises.

| Session | Learning Area | Practical Focus |
|---|---|---|
| RV-D2SK1 | Application Binary Interface | Register conventions, memory allocation and load/store operations |
| RV-D2SK2 | ABI Function Calls | Assembly algorithms and function-call analysis |
| RV-D2SK3 | Basic Verification | Running a C program on a RISC-V CPU using Icarus Verilog |

**Key concepts explored:**
- Application Binary Interface (ABI).
- Memory allocation for double words.
- Load, add and store instructions.
- RISC-V 32-register organization and ABI names.
- Sum of numbers using assembly language.
- Assembly function calls.
- C programs involving function calls.
- Basic verification flow using Icarus Verilog.

---

## 03. Technical Learning Areas

This portfolio focuses on developing an understanding of the following interconnected areas:

| Domain | Areas of Exploration |
|---|---|
| Computer Architecture | RISC-V ISA and processor fundamentals |
| Number Systems | Binary, signed and unsigned 64-bit integers |
| Compiler Technology | RISC-V GCC and disassembly |
| Assembly Programming | RISC-V instructions and function calls |
| ABI | Registers, memory allocation and calling conventions |
| Processor Simulation | Spike simulator |
| Hardware Verification | Icarus Verilog and basic verification flow |
| Programming | C programming and assembly language |

## 04. Tools & Technologies

The following tools and technologies are part of the training workflow.

- **RISC-V ISA** — Instruction set architecture.
- **RISC-V GNU Toolchain** — Compilation and assembly generation.
- **C Programming** — Software-level algorithm implementation.
- **RISC-V Assembly** — Understanding processor instructions.
- **Spike Simulator** — Instruction-set simulation and debugging.
- **Icarus Verilog** — Hardware simulation and verification.
- **Verilog HDL** — Hardware description language concepts.

## 05. Repository Organization

The repository follows the original training sequence so that every lesson can be explored independently.

```text
riscv-processor-design/
│
├── README.md
│
├── Day-01_RISCV-ISA-and-Toolchain/
│   │
│   ├── SK1_RISCV-Fundamentals/
│   │   ├── Notes/
│   │   └── Diagrams/
│   │
│   ├── SK2_Software-Toolchain/
│   │   ├── Notes/
│   │   ├── C-Programs/
│   │   ├── Assembly/
│   │   ├── Commands/
│   │   └── Outputs/
│   │
│   └── SK3_Integer-Representations/
│       ├── Notes/
│       ├── C-Programs/
│       └── Outputs/
│
├── Day-02_ABI-and-Verification/
│   │
│   ├── SK1_Application-Binary-Interface/
│   │   ├── Notes/
│   │   └── Diagrams/
│   │
│   ├── SK2_ABI-Function-Calls/
│   │   ├── Notes/
│   │   ├── C-Programs/
│   │   ├── Assembly/
│   │   └── Outputs/
│   │
│   └── SK3_Basic-Verification-Flow/
│       ├── Notes/
│       ├── C-Programs/
│       ├── Verilog/
│       ├── Testbench/
│       └── Simulation-Results/
│
├── Resources/
│   ├── Commands.md
│   └── References.md
│
└── Learning-Progress/
    └── Learning-Log.md
```

## 06. Documentation Methodology

Each training lesson will be documented using a practical, experiment-oriented approach.

**Concept Understanding**
- Detailed explanations of the topics covered.
- Important technical terminology.
- Architecture and instruction-level understanding.

**Practical Implementation**
- Source code and programming exercises.
- Compiler commands and execution steps.
- Assembly code and instruction analysis.

**Experimental Evidence**
- Terminal outputs.
- Simulation observations.
- Relevant screenshots and diagrams.
- Debugging notes and solutions.

**Learning Outcomes**
- What the experiment demonstrates.
- Technical observations.
- Important conclusions from each lesson.

## 07. Learning Objectives

The overall objective is to develop a strong foundation in processor architecture and understand the relationship between software and hardware.

By progressing through these sessions, I aim to:

1. Understand the fundamentals of RISC-V ISA.
2. Explore how C programs are compiled into machine-level instructions.
3. Interpret RISC-V assembly and disassembled code.
4. Understand signed and unsigned number operations.
5. Learn ABI conventions and processor register organization.
6. Analyze function calls at the assembly level.
7. Gain practical exposure to processor simulation and verification.

## 08. Training Progress

| Training Module | Progress |
|---|---|
| Day 1 – RISC-V ISA & GNU Toolchain | In Progress |
| Day 2 – ABI & Basic Verification | In Progress |

*Progress will be updated as each lesson, experiment and documentation task is completed.*

## 09. About the Learning Journey

This repository is maintained as a continuous record of my technical development in RISC-V processor architecture and chip design.

The intention is to go beyond understanding individual instructions and gradually build an understanding of how software, compilers, instruction sets and processor hardware work together.

**Understand the Architecture. Explore the Instructions. Experiment with the Hardware.**

---

*Anurag Institute Chip Design Program | RISC-V Learning Portfolio*
