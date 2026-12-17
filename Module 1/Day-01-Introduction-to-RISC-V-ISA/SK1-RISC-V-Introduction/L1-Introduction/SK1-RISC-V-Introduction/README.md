# SK1 – RISC-V Introduction

## Overview

This lesson connects three important levels of a RISC-V processor:

1. **Software view** – a C program and the machine instructions generated from it.
2. **RTL implementation** – the processor described using Verilog, such as the PicoRV32 core.
3. **Physical-design view** – the placed-and-routed standard cells that form the chip layout.

The key idea is that a RISC-V processor is not just an instruction set or a C program. It is a complete hardware implementation that executes the instructions defined by the RISC-V ISA.

---

## Image 1 – RISC-V architecture, implementation and physical layout

![RISC-V architecture, implementation and physical layout](images/01-riscv-architecture-to-layout.webp)

### What the image shows

The image combines a software example, its disassembly, a Verilog processor implementation, and a physical layout.

#### 1. C source code: `swap.c`

The C function swaps two neighbouring elements in an array:

```c
#include <stdio.h>

void swap(size_t my[], size_t s)
{
    size_t temp;
    temp = my[s];
    my[s] = my[s+1];
    my[s+1] = temp;
}
```

- `size_t` is an unsigned integer type commonly used for sizes and array indexes.
- `temp` temporarily stores the first array element.
- `my[s]` is replaced by `my[s+1]`.
- `my[s+1]` receives the original value stored in `temp`.

For example, if the two values are `12` and `25`, after the swap they become `25` and `12`.

#### 2. RISC-V disassembly

The command shown is:

```bash
riscv64-unknown-elf-objdump -d swap.o
```

`objdump` displays the machine-code instructions in a human-readable assembly format.

The output contains:
- instruction addresses or offsets,
- encoded instruction bits/hexadecimal values,
- assembly mnemonics such as `addi`, `sd`, and `ld`.

Examples:
- `addi` performs addition with an immediate constant.
- `sd` stores a doubleword to memory.
- `ld` loads a doubleword from memory.

The compiler translates C operations into RISC-V instructions. The exact instruction sequence can vary with compiler version, optimization level, target options, and calling convention.

#### 3. RISC-V processor RTL: PicoRV32

The lower part of the image shows Verilog code for a processor module named `picorv32`.

RTL (Register Transfer Level) describes how digital hardware behaves:
- registers store state,
- combinational logic calculates values,
- control logic selects operations,
- clocked logic updates state.

PicoRV32 is an example of a RISC-V CPU core implemented in Verilog. Its RTL is the hardware that decodes and executes supported RISC-V instructions.

#### 4. Physical layout using Qflow

The right side shows a physical-design layout labelled `Layout (qflow)`.

A digital design flow converts RTL into a physical arrangement of standard cells and interconnections. The layout view can contain:
- standard-cell instances,
- placement rows,
- routing wires,
- power and signal connections.

The dense layout is not source code. It is a physical representation of the hardware after implementation steps.

### End-to-end relationship

```text
C source code
     |
     v
RISC-V compiler
     |
     v
RISC-V machine instructions
     |
     v
RISC-V CPU RTL (Verilog)
     |
     v
Synthesis and physical-design flow
     |
     v
Placed-and-routed chip layout
```

**Important distinction:** The C compiler produces software instructions for a RISC-V processor. Synthesis tools translate the processor's Verilog RTL into a gate-level hardware representation. These are two different flows that meet when the processor executes the compiled program.

---

## Image 2 – Connecting the software and hardware views

![Software and hardware implementation relationship](images/02-riscv-implementation-flow.webp)

This annotated image emphasizes the relationship between the three views.

### RISC-V Architecture

The software side shows a C function and the corresponding disassembled RISC-V instructions. The ISA (Instruction Set Architecture) defines the instructions and programmer-visible behaviour that software expects from the processor.

### Implementation – PicoRV32 CPU core

The highlighted Verilog region represents the processor implementation. It contains the logic that interprets instruction encodings and performs the operations required by the ISA.

The implementation must follow the architectural behaviour for the instructions it supports. A processor core may support a defined subset or extension set of the RISC-V architecture.

### Layout – Qflow

The layout is the physical-design result. RTL is processed through hardware-design tools such as synthesis, placement and routing to produce a physical arrangement of cells and wires.

### Main learning

- **ISA** tells software which instructions are available and what they mean.
- **Assembly** is a human-readable representation of machine instructions.
- **RTL** describes the hardware that implements instruction execution.
- **Physical layout** represents the implemented hardware cells and their connections.

---

## Key concepts to remember

| Term | Meaning |
|---|---|
| ISA | Contract between software and processor hardware |
| C program | High-level software written by the programmer |
| Assembly | Human-readable form of processor instructions |
| Machine code | Binary encoding of instructions |
| Compiler | Converts source code into target instructions |
| RTL | Hardware behaviour described using a language such as Verilog |
| Synthesis | Converts RTL into a gate-level representation |
| Physical design | Places cells and creates routing connections |
| Qflow | Open-source digital physical-design flow |

## Practical commands

```bash
# Display the C source
cat swap.c

# Disassemble the object file
riscv64-unknown-elf-objdump -d swap.o

# Display the Verilog processor source (example filename)
less picorv32.v
```

The commands assume the corresponding files and RISC-V toolchain are installed in the working environment.

## Learning outcomes

After studying this lesson, I should be able to:

1. Explain the difference between RISC-V ISA and a RISC-V CPU implementation.
2. Describe how a C program is compiled into RISC-V machine instructions.
3. Read basic RISC-V disassembly output.
4. Recognize Verilog RTL as a description of processor hardware.
5. Explain how RTL synthesis and physical design lead to a chip layout.
6. Connect software execution with the hardware that performs it.

## Personal learning summary

This lesson helped me understand the complete connection between software and hardware in RISC-V. A C program is compiled into RISC-V instructions, and a RISC-V CPU core implemented in Verilog executes those instructions. The RTL can then pass through synthesis and physical-design stages to create a layout of standard cells and routing. This gives me a foundation for moving from ISA-level learning toward RTL design and chip implementation.

---

*Repository note: Keep each lesson's screenshots in its local `images/` directory. The relative image links above will render on GitHub when the README and `images` folder are uploaded together.*
