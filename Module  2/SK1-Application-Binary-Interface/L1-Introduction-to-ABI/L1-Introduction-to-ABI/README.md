# L1 – Introduction to Application Binary Interface (ABI)

## Learning objectives

This lesson introduces the **Application Binary Interface (ABI)** and explains how software communicates with the RISC-V processor and operating-system environment.

After this lesson, you should be able to:

- Distinguish ISA, ABI, API, and RTL.
- Explain why an ABI is needed by compiled programs.
- Recognize RISC-V assembly instructions in a disassembly listing.
- Identify common RISC-V register names and their ABI roles.
- Understand the meaning of XLEN and the difference between RV32 and RV64.
- Explain how the ABI helps separately compiled software components work together.

---

## 1. RV64I base integer instructions

![RV64I base integer instruction disassembly](images/01-rv64i-base-integer-instructions-disassembly.webp)

The slide shows a disassembly listing: machine-code instruction words alongside their human-readable RISC-V assembly mnemonics and operands.

A processor executes binary machine instructions. Assembly language is a readable representation of those instructions.

Some instructions visible in the listing include:

| Instruction | Basic purpose |
|---|---|
| `lui` | Load an upper immediate value into a register |
| `addi` | Add an immediate constant to a register |
| `mv` | Assembly pseudoinstruction that copies a register value |
| `sd` | Store a doubleword (64 bits) to memory |
| `ld` | Load a doubleword (64 bits) from memory |
| `auipc` | Add an upper immediate to the program counter |
| `jalr` | Jump to an address formed from a register and immediate |
| `lw` | Load a 32-bit word, sign-extending it on RV64 |
| `mulw` | Multiply word-sized operands and sign-extend the 32-bit result on RV64 |
| `divw` | Divide word-sized signed operands on RV64 |

The `mv` mnemonic is a pseudoinstruction. It is normally assembled into a real instruction such as `addi rd, rs, 0`. Other pseudoinstructions may also appear in disassembly output.

### How to read a disassembly line

A typical line contains:

1. An instruction address or offset.
2. The encoded machine instruction.
3. The assembly mnemonic.
4. The operands, usually registers and/or immediate values.

For example:

```asm
addi sp, sp, -48
```

This subtracts 48 from the stack pointer (`sp`), reserving stack space for the function's local data and saved registers.

```asm
sd ra, 40(sp)
```

This stores the return-address register (`ra`) at an offset of 40 bytes from the current stack pointer.

```asm
ld ra, 40(sp)
```

This loads the saved return address back from the stack.

The exact sequence depends on the compiler, optimization level, ABI, and source program. The important point is that compiler-generated assembly follows the platform's ABI rules.

---

## 2. What is an ABI?

![Disassembly annotated with ABI register names](images/02-application-binary-interface-register-usage.webp)

**ABI stands for Application Binary Interface.**

An ABI is a low-level contract that defines how compiled software components interact. It specifies conventions such as:

- Which registers carry function arguments.
- Which register carries a function's return value.
- Which registers a called function must preserve.
- How the stack is organized and aligned.
- How data types are represented and aligned.
- How compiled code interfaces with the operating system and runtime environment.

An ABI is important because different source files, libraries, and toolchain components may be compiled separately. They must agree on the same binary-level conventions to work together correctly.

### Simple example

Suppose one C file calls a function defined in another C file:

```c
int add_numbers(int a, int b);

int main(void) {
    int result = add_numbers(10, 20);
    return result;
}
```

The compiler must follow a shared convention for passing `10` and `20` to `add_numbers`, receiving the result, and handling the return address. The ABI defines those conventions.

---

## 3. ABI analogy: buildings and users

![ABI interface analogy](images/03-abi-interface-analogy.webp)

The slide uses a building and its users to explain the idea of an interface.

- A building can have many internal construction details, such as bricks and plumbing.
- Users generally need a consistent, usable appearance and functionality.
- Users do not need to know every internal construction detail to use the building.

In software, the same idea applies:

- The processor implementation may have complex internal design details.
- Software needs a stable interface and agreed rules to interact with it.
- The ABI provides those binary-level rules.

The analogy helps explain why software can work across different processor implementations when they support the same ISA and compatible ABI.

---

## 4. ABI separates implementation from software expectations

![Computer implementation and user-facing functionality](images/04-abi-hardware-software-contract.webp)

A computer may be designed for high performance, low power, or a particular cost target. Those implementation choices can differ.

However, software expects the processor platform to follow defined rules for instruction behavior and binary interfaces.

For example, two different RV64 processor implementations may have different:

- Pipeline depths.
- Cache sizes.
- Branch predictors.
- Clock frequencies.
- Power-management strategies.

If they implement the required ISA extensions and use compatible software conventions, the same appropriately built program can run on both.

**Key distinction:** The ISA specifies the instructions and their architectural behavior. The ABI specifies conventions used by compiled software, such as calling conventions and data layout.

---

## 5. API, ABI, ISA, operating system, and RTL

![Software and hardware layers showing API, ABI, ISA and RTL](images/05-api-abi-isa-and-rtl-layers.webp)

This slide connects the major layers between an application and processor hardware.

### API – Application Programming Interface

An API is a source-level interface used by programmers. It includes function names, parameters, return types, and documented behavior.

Examples:

- C standard library functions such as `printf()`.
- C++ standard library interfaces.
- Java library methods.

An API describes how a programmer uses a software component. It does not, by itself, define the exact machine-level calling convention.

### ABI – Application Binary Interface

The ABI defines how compiled components interact at the binary level. It covers calling conventions, registers, stack rules, data layout, and other platform conventions.

### ISA – Instruction Set Architecture

The ISA defines the instructions visible to software and their architectural behavior.

Examples include:

- RISC-V
- ARM
- x86

The RISC-V ISA defines instructions such as integer arithmetic, loads, stores, and branches.

### RTL – Register Transfer Level

RTL describes digital hardware behavior in a hardware description language such as Verilog or SystemVerilog. It is used to design and implement the processor hardware.

### Simplified software-to-hardware flow

```text
Application source code
        |
        v
API / libraries
        |
        v
Compiler and linker
        |
        v
ABI-compatible executable
        |
        v
ISA machine instructions
        |
        v
Processor hardware implementation (RTL)
```

The operating system and runtime provide services to applications. System calls are one controlled way for applications to request services from the operating system. A system-call interface is related to, but not identical to, the ordinary function-calling convention used between application functions.

---

## 6. RISC-V registers and XLEN

![RISC-V integer register file and XLEN](images/06-riscv-register-file-xlen.webp)

RISC-V has 32 integer registers, named `x0` through `x31`.

The register width is determined by **XLEN**:

- RV32: XLEN = 32 bits.
- RV64: XLEN = 64 bits.

The slide highlights the register names and shows the relationship between XLEN and the RV32/RV64 architectures.

### Important integer registers

| Register | ABI name | Common role |
|---|---|---|
| `x0` | `zero` | Always reads as zero |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x3` | `gp` | Global pointer |
| `x4` | `tp` | Thread pointer |
| `x5`–`x7` | `t0`–`t2` | Temporaries |
| `x8`–`x9` | `s0`–`s1` | Saved registers; `s0` may be frame pointer |
| `x10`–`x17` | `a0`–`a7` | Function arguments; `a0`–`a1` also return values |
| `x18`–`x27` | `s2`–`s11` | Saved registers |
| `x28`–`x31` | `t3`–`t6` | Temporaries |

### Caller-saved and callee-saved

The ABI divides registers into groups according to who must preserve their values across a function call.

- **Caller-saved registers:** The calling function must save a value itself if it needs that value to survive a call.
- **Callee-saved registers:** A called function must restore these registers if it changes them.

For the standard RISC-V integer calling convention:

- `a0`–`a7` and `t0`–`t6` are caller-saved.
- `s0`–`s11` are callee-saved.
- `sp` must be maintained according to the ABI's stack rules.
- `ra` holds the return address; functions that need to preserve it across another call typically save it.

`x0` is hardwired to zero. Writing to it does not change its value.

### Why are registers important in ABI?

When a function receives arguments, performs calculations, and returns a result, the ABI tells the compiler which registers to use and which values must be preserved. This makes function calls predictable across separately compiled code.

---

## 7. Practical example: function arguments and return value

Consider:

```c
int add(int a, int b) {
    return a + b;
}

int main(void) {
    int result = add(5, 7);
    return result;
}
```

Under the standard RISC-V integer calling convention:

- The first argument (`a`) is passed in `a0` (`x10`).
- The second argument (`b`) is passed in `a1` (`x11`).
- The return value is placed in `a0`.

A simplified conceptual assembly sequence for the addition is:

```asm
add a0, a0, a1
ret
```

Here:

- `add a0, a0, a1` adds the two argument values and places the result in `a0`.
- `ret` is a pseudoinstruction for returning through the address in `ra`.

This is a simplified illustration; actual compiler output may differ.

---

## 8. Key learning outcomes

- ABI means Application Binary Interface.
- ABI rules allow separately compiled programs and libraries to work together.
- API is a programmer-facing source interface; ABI is a compiled binary-level contract.
- ISA defines the processor instructions and their architectural behavior.
- RTL describes the hardware implementation.
- RISC-V has 32 integer registers (`x0`–`x31`).
- RV32 uses 32-bit XLEN, while RV64 uses 64-bit XLEN.
- `a0`–`a7` are used for arguments; `a0`–`a1` also carry return values.
- `sp` is the stack pointer and `ra` is the return-address register.
- Disassembly helps connect machine-code encodings to assembly instructions.

---

## 9. Self-check questions

1. What is the full form of ABI?
2. What is the difference between API and ABI?
3. What is the difference between ABI and ISA?
4. What does RTL describe?
5. How many integer registers are present in the RISC-V integer register file?
6. What is XLEN in RV32 and RV64?
7. Which register is used as the stack pointer?
8. Which registers normally carry the first two integer function arguments?
9. Which register carries an integer return value?
10. What is the purpose of caller-saved and callee-saved registers?
11. What does `sd ra, 40(sp)` do?
12. Why must separately compiled software components follow a compatible ABI?

---

*Training note: This README is based on the six supplied class screenshots. It explains the concepts illustrated in the slides and adds standard RISC-V calling-convention details to make the lesson useful for revision and practical learning.*
