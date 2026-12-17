<div align="center">

# RISC-V Core Training — Day 1

### Fundamentals • C Programming • RISC-V Toolchain • Binary Representation

**Personal Learning Documentation | Day 1 Completed**

</div>

---

## Repository purpose

This repository documents the concepts, commands, C programming exercises, simulator workflow, and number-representation fundamentals covered during Day 1 of RISC-V core training.

The documentation is arranged lesson by lesson using the labels **D1 SK1 L1–L3**, **D1 SK2 L1–L3**, and **D1 SK3 L1–L3**. Each lesson explains the concept, provides practical examples, and records the key learning outcome.

## Repository structure

```text
RISC-V-Core-Training/
└── Day-01/
    ├── README.md
    └── images/
        ├── isa-fundamentals.jpg
        ├── riscv-basics-and-data-widths.jpg
        ├── integer-representation-overview.jpg
        ├── signed-number-example.jpg
        ├── twos-complement-example.jpg
        ├── integer-data-types.png
        ├── terminal-output-experiments.png
        ├── unsigned-integer-lab.png
        ├── signed-integer-lab.png
        └── signed-unsigned-representation.jpg
```

## Day 1 at a glance

| Session | Coverage |
|---|---|
| SK1 | RISC-V introduction, ISA, software-to-hardware flow and architecture fundamentals |
| SK2 | C programming, cross-compilation, disassembly and Spike simulation |
| SK3 | Binary representation, signed/unsigned integers, two's complement and integer limits |

---

# Session 1 — RISC-V fundamentals

## D1 SK1 L1 — Introduction to the RISC-V core training

> Class screenshot intentionally omitted as requested. The explanation below records the learning from this lesson.

### What this image introduces

This opening part establishes the purpose of the training: understanding how a processor works, how software communicates with processor hardware, and how to move from a C program to instructions that a RISC-V processor can execute.

RISC-V is an **Instruction Set Architecture (ISA)**. It is an open and modular instruction-set standard. It specifies the instructions and architectural behavior that a compatible processor must support.

### Important terms

- **Processor / CPU:** The hardware that fetches, decodes and executes instructions.
- **ISA:** The software-visible contract that defines the instructions, registers and behavior of a processor.
- **RTL (Register Transfer Level):** A hardware-description level used to describe how data moves between registers and how logic operates.
- **Simulation:** Testing a design or program in a model before using physical hardware.
- **Synthesis:** Converting RTL into a gate-level hardware representation using a cell library.

### Why learn software before hardware design?

A processor is designed to execute instructions. Before designing or understanding its internal hardware, we need to know:
1. What instructions software expects the processor to execute.
2. How a compiler generates those instructions.
3. What registers and data widths the instructions use.
4. How the hardware performs the required operations.

This creates the connection between software programming and digital hardware design.

### My learning

I understood that RISC-V training is not only about writing C programs. It connects programming, compiler output, the ISA, RTL design and the implementation of a processor core.

---

## D1 SK1 L2 — From applications to processor hardware

![D1 SK1 L2 — Application-to-hardware concept](images/isa-fundamentals.jpg)

### Main concept

A program written by a human is not directly understood as C language by a processor. It passes through several software and hardware layers.

```text
Application / C source code
          |
          v
Compiler and toolchain
          |
          v
Assembly instructions
          |
          v
Machine-code instruction bits
          |
          v
RISC-V processor core
          |
          v
Digital hardware operations
```

### Explanation of each stage

1. **Application:** The problem we want to solve, such as adding numbers, sorting data or controlling a device.
2. **C source code:** A human-readable way to express the required algorithm.
3. **Compiler:** Translates C into instructions for a selected target architecture.
4. **Assembly:** A readable representation of processor instructions, such as `add`, `sub`, `lw` or `sw`.
5. **Machine code:** The binary encoding of instructions.
6. **Processor core:** Fetches, decodes and executes the instructions.

### ISA and RTL are different

- **ISA describes what the processor must do.** It defines the programmer-visible behavior.
- **RTL describes how a particular hardware design does it.** It describes registers, combinational logic, control and data movement.

For example, the ISA may define an integer addition instruction. The RTL implementation describes the register reads, ALU operation and register write-back that implement it.

### From RTL towards a chip

A simplified hardware-design flow is:

```text
ISA requirements
      |
      v
Microarchitecture planning
      |
      v
RTL coding
      |
      v
RTL simulation and verification
      |
      v
Logic synthesis
      |
      v
Physical design
      |
      v
Fabricated chip
```

**Important:** The ISA is a specification; RTL is one possible implementation of that specification. Different processor designs can implement the same ISA.

### My learning

I learned how an application ultimately becomes machine instructions and how those instructions are implemented by processor hardware. This is the bridge between software development and VLSI design.

---

## D1 SK1 L3 — RISC-V instruction categories and architecture basics

![D1 SK1 L3 — RISC-V basics](images/riscv-basics-and-data-widths.jpg)

### Arithmetic categories introduced

The class grouped arithmetic operations into four broad categories:

| Operation | Meaning | Example |
|---|---|---|
| Integer addition | Adds integer values | 10 + 20 |
| Floating-point addition | Adds values that may contain fractions | 2.5 + 1.25 |
| Integer multiplication/division | Multiplies or divides integers | 20 × 4 |
| Floating-point multiplication/division | Multiplies or divides fractional values | 5.5 ÷ 2.0 |

### RISC-V base ISA and extensions

RISC-V uses a base ISA plus optional extensions.

| Name | Meaning |
|---|---|
| RV32 | 32-bit integer register width |
| RV64 | 64-bit integer register width |
| I | Base integer instruction set |
| M | Integer multiplication and division |
| F | Single-precision floating-point extension |
| D | Double-precision floating-point extension |

Examples:
- `RV64I`: 64-bit base integer ISA.
- `RV64IM`: RV64 base integer ISA plus multiplication/division.
- `RV64IMFD`: RV64 with integer, multiplication/division and floating-point extensions.

### What does RV64 mean?

RV64 means the architecture has 64-bit general-purpose integer registers and a 64-bit integer address model. It does **not** mean that every C data type is 64 bits. For example, in the LP64 environment shown in this workshop, `int` is 4 bytes while `long long int` is 8 bytes.

### Registers and the stack pointer

A processor uses registers as fast storage locations for operands, addresses and intermediate results. In the RISC-V integer register convention:
- `x0` is hardwired to zero.
- `x1` is conventionally the return-address register (`ra`).
- `x2` is conventionally the stack pointer (`sp`).
- `x10`–`x17` are conventionally argument/return-value registers (`a0`–`a7`).

The **stack** is a memory region used for function calls, local storage and saved register values. The stack pointer identifies the current top of the stack according to the ABI convention.

### My learning

I understood that RISC-V is modular. The base ISA provides essential integer operations, while extensions add capabilities such as multiplication, division and floating-point arithmetic. I also learned that registers and the ABI conventions help software interact correctly with the processor.

---

# Session 2 — C programming and the RISC-V software toolchain

## D1 SK2 L1 — C program: Sum of numbers from 1 to N

![D1 SK2 L1 — C program and terminal exercise](images/terminal-output-experiments.png)

### Problem statement

Write a C program that reads a number `N` and calculates:

\[
1 + 2 + 3 + \cdots + N
\]

### C program

```c
#include <stdio.h>

int main(void)
{
    int n;
    int sum = 0;

    printf("Enter N: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum from 1 to %d = %d\n", n, sum);
    return 0;
}
```

### Explanation, line by line

- `#include <stdio.h>` provides standard input/output functions such as `printf()` and `scanf()`.
- `int main(void)` is the program's entry point.
- `int n;` stores the number entered by the user.
- `int sum = 0;` initializes the accumulator to zero.
- `scanf("%d", &n);` reads an integer. The `&` supplies the address where the value should be stored.
- `for (int i = 1; i <= n; i++)` repeats the loop from 1 through N.
- `sum = sum + i;` adds the current loop value to the running total.
- `printf()` displays the result.
- `return 0;` indicates successful program completion.

### Dry run for N = 5

| Iteration | `i` | Previous sum | New sum |
|---:|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 2 | 2 | 1 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 4 | 6 | 10 |
| 5 | 5 | 10 | 15 |

Expected output:

```text
Enter N: 5
Sum from 1 to 5 = 15
```

Another example: for `N = 100`, the answer is `5050`.

### Mathematical formula

The same sum can be calculated using:

\[
S = \frac{N(N+1)}{2}
\]

For `N = 5`:

\[
S = \frac{5(5+1)}{2} = 15
\]

The loop method performs repeated additions. The formula method uses multiplication and division. Both express the same mathematical result.

### My learning

I practised how a C program accepts input, uses a loop, updates a variable and prints the result. This simple program becomes useful for observing how a compiler translates C operations into RISC-V instructions.

---

## D1 SK2 L2 — Native GCC, RISC-V cross-compilation and disassembly

![D1 SK2 L2 — Compiler and terminal workflow](images/terminal-output-experiments.png)

### What is compilation?

Compilation converts source code into a form that a target machine can execute. A native compiler targets the machine on which it runs. A cross-compiler runs on one machine but generates code for another architecture.

### Native compilation

```bash
gcc sum1ton.c -o sum1ton
./sum1ton
```

- `gcc` invokes the host system's C compiler.
- `sum1ton.c` is the source file.
- `-o sum1ton` names the generated executable.
- `./sum1ton` runs the executable on the host machine.

### RISC-V cross-compilation

The workshop used a RISC-V GCC toolchain:

```bash
riscv64-unknown-elf-gcc -O2 -march=rv64i -mabi=lp64 \
    -o sum1ton_riscv sum1ton.c
```

Meaning of the important options:

| Option | Meaning |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V cross-compiler |
| `-O2` | Enables compiler optimization level 2 |
| `-march=rv64i` | Selects the RV64I instruction architecture |
| `-mabi=lp64` | Selects the LP64 calling/data ABI |
| `-o sum1ton_riscv` | Sets the output file name |

The exact options must match the installed compiler, libraries and runtime. A bare-metal `unknown-elf` toolchain and a Linux runtime are not automatically interchangeable.

### What is disassembly?

Disassembly converts machine-code instruction bytes into readable assembly mnemonics. It helps us inspect what the compiler generated.

Typical command:

```bash
riscv64-unknown-elf-objdump -d sum1ton_riscv
```

A disassembly listing commonly contains:
- Instruction address.
- Machine-code bytes.
- Assembly mnemonic.
- Operands such as registers and immediate values.

### Why disassembly matters

It helps answer questions such as:
- Did the compiler generate an `add` instruction?
- Which registers hold the variables?
- How is the loop implemented?
- Did optimization remove or simplify some operations?
- Which instructions are used for memory access and branching?

### My learning

I learned the difference between compiling for the host computer and cross-compiling for RISC-V. I also understood that disassembly is an important step for connecting C code with the actual ISA instructions.

---

## D1 SK2 L3 — Running a RISC-V program with Spike

![D1 SK2 L3 — RISC-V terminal execution](images/terminal-output-experiments.png)

### What is Spike?

**Spike** is a RISC-V ISA simulator. It models RISC-V architectural behavior so that we can execute and inspect RISC-V programs without requiring a physical RISC-V processor.

### What is the proxy kernel (`pk`)?

The proxy kernel is a small runtime support program used with Spike for suitable RISC-V application binaries. It handles basic environment services, including system-call support for programs built for a compatible environment.

### Basic execution flow

```text
C source code
     |
     v
RISC-V GCC cross-compiler
     |
     v
RISC-V executable
     |
     v
Spike simulator + compatible pk
     |
     v
Program output
```

Example command used in the workshop:

```bash
spike pk sum1ton_riscv
```

The command is valid only when the executable format, ABI, libraries and runtime are compatible with the installed Spike and `pk` setup.

### What happens during execution?

1. Spike loads the RISC-V executable.
2. The simulated processor begins at the program's entry point.
3. Instructions are fetched and decoded.
4. The simulator performs the architectural operation of each instruction.
5. The program eventually prints its result through the supported runtime.

### Simulation versus physical hardware

| Spike simulation | Physical processor |
|---|---|
| Executes a software model of the ISA | Executes instructions in actual hardware |
| Useful for learning and architectural testing | Used in real systems |
| Does not require a RISC-V chip | Requires a fabricated or available RISC-V processor |

### My learning

I learned how to execute a RISC-V-targeted program in a simulator. This completes the basic software flow: write C code, cross-compile it, and run the generated RISC-V program in Spike.

---

# Session 3 — Number representation and integer limits

## D1 SK3 L1 — Binary numbers, data widths and unsigned 64-bit values

![D1 SK3 L1 — Binary representation and data widths](images/integer-representation-overview.jpg)

### Decimal and binary number systems

Humans commonly use the decimal number system (base 10), which has ten digits: 0 to 9. Digital systems use binary (base 2), which has only two digits: 0 and 1.

Each binary digit is called a **bit**.

Examples:

| Decimal | Binary |
|---:|---|
| 0 | 0 |
| 1 | 1 |
| 2 | 10 |
| 3 | 11 |
| 4 | 100 |
| 5 | 101 |
| 8 | 1000 |
| 10 | 1010 |

### Bits, bytes, words and doublewords

| Unit | Size |
|---|---:|
| Bit | 1 binary digit |
| Byte | 8 bits |
| RISC-V word | 32 bits = 4 bytes |
| Doubleword | 64 bits = 8 bytes |

A 64-bit doubleword contains 64 binary positions. Each position represents a power of two.

### Unsigned binary interpretation

For an unsigned 64-bit number, all bit positions have positive weights:

\[
b_{63}2^{63} + b_{62}2^{62} + \cdots + b_1 2^1 + b_0 2^0
\]

Each bit `b` is either 0 or 1.

The smallest unsigned 64-bit value is:

\[
0
\]

The largest is:

\[
2^{64}-1 = 18,446,744,073,709,551,615
\]

Therefore, the unsigned 64-bit range is:

\[
0 \text{ to } 18,446,744,073,709,551,615
\]

### Why does 64 bits produce this range?

Each bit has two possible states. Therefore, 64 bits can represent:

\[
2^{64}
\]

different bit patterns. Since counting begins at zero, the maximum value is one less than the number of patterns.

### My learning

I learned the relationship between binary representation and storage width. I can now explain why an unsigned 64-bit value ranges from zero to \(2^{64}-1\).

---

## D1 SK3 L2 — Signed numbers and two's-complement representation

![D1 SK3 L2 — Signed number and two's-complement example](images/signed-number-example.jpg)

### Why do we need signed numbers?

Unsigned integers represent zero and positive values. Signed integers must represent both positive and negative values.

RISC-V uses **two's complement** for signed integer representation.

For an N-bit signed two's-complement value:
- The most significant bit (MSB) has negative weight.
- The remaining bits have positive weights.
- MSB `0` indicates a non-negative value.
- MSB `1` indicates a negative value.

For a 64-bit signed number, the range is:

\[
-2^{63} \text{ to } 2^{63}-1
\]

That is:

- Minimum: `-9,223,372,036,854,775,808`
- Maximum: `9,223,372,036,854,775,807`

### Example: represent -2 in 8 bits

Start with positive 2:

```text
00000010
```

**Step 1 — Invert every bit**

```text
11111101
```

**Step 2 — Add 1**

```text
  11111101
+ 00000001
----------
  11111110
```

Therefore, `11111110` is the 8-bit two's-complement representation of `-2`.

### Why does invert + 1 work?

Two's complement is designed so that addition and subtraction can use the same binary adder hardware. The representation makes arithmetic operations practical without requiring a separate sign-handling adder for every operation.

### Signed versus unsigned interpretation of the same bits

The bit pattern:

```text
11111110
```

- As an unsigned 8-bit value: `254`.
- As a signed 8-bit two's-complement value: `-2`.

The bits have not changed. Only their interpretation has changed.

### My learning

I learned that the MSB is not simply a separate sign symbol in two's complement. It participates in the numeric value with a negative weight. I also practised the invert-and-add-one method for representing negative numbers.

---

## D1 SK3 L3 — C data types and the highest/lowest number lab

![D1 SK3 L3 — C integer data types and format specifiers](images/integer-data-types.png)

### Data types shown in the class

The slide lists the following sizes and `printf` format specifiers for the LP64-style environment used in the lab:

| C data type | Memory | `printf` specifier |
|---|---:|---|
| `unsigned int` | 4 bytes | `%u` |
| `int` | 4 bytes | `%d` |
| `unsigned long long int` | 8 bytes | `%llu` |
| `long long int` | 8 bytes | `%lld` |

The actual size of a C type depends on the implementation and ABI. `sizeof(type)` can be used to check it.

### Why format specifiers matter

The format specifier tells `printf()` how to interpret the argument:
- `%d` prints an `int`.
- `%u` prints an `unsigned int`.
- `%lld` prints a `long long int`.
- `%llu` prints an `unsigned long long int`.

The format specifier must match the type passed to the function.

### Unsigned maximum-value lab

The goal is to print the maximum value of an unsigned 64-bit integer.

Recommended portable C program:

```c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    unsigned long long int max = ULLONG_MAX;

    printf("Highest unsigned long long int = %llu\n", max);
    return 0;
}
```

Expected output when `unsigned long long` is 64 bits:

```text
Highest unsigned long long int = 18446744073709551615
```

### Signed maximum/minimum-value lab

The goal is to find the largest and smallest values of a signed 64-bit `long long int`.

```c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    printf("Highest signed long long int = %lld\n", LLONG_MAX);
    printf("Lowest signed long long int = %lld\n", LLONG_MIN);

    return 0;
}
```

Expected output when `long long` is 64 bits:

```text
Highest signed long long int = 9223372036854775807
Lowest signed long long int = -9223372036854775808
```

### Important observation from the terminal experiments

The class screenshots show several experiments using `pow(2, 10)`, `pow(2, 63)` and `pow(2, 127)`, followed by type casts. Some outputs changed unexpectedly, including `1023`, `0` and `-1024`.

This is a useful lesson: `pow()` from `<math.h>` returns a floating-point `double`, not an exact integer. Large powers may not be represented exactly as a `double`, and converting a value that is outside the destination integer type's range is not a reliable way to calculate integer limits.

Also, casting to `int` before storing the result in `long long int` does not make the intermediate calculation 64-bit. The cast to `int` happens first.

**Better approach:** use the standard macros from `<limits.h>`:
- `INT_MAX` and `INT_MIN` for `int`.
- `UINT_MAX` for `unsigned int`.
- `LLONG_MAX` and `LLONG_MIN` for `long long int`.
- `ULLONG_MAX` for `unsigned long long int`.

### Commands used in the workshop environment

Edit the source:

```bash
vim signedHighest.c
```

Compile for the RISC-V target (use flags compatible with the installed toolchain/runtime):

```bash
riscv64-unknown-elf-gcc -O2 -march=rv64i -mabi=lp64 \
    -o signedHighest.elf signedHighest.c
```

Run in Spike when the binary and runtime are compatible:

```bash
spike pk signedHighest.elf
```

### My learning

I learned how C data types determine the range of values that can be stored, why signed and unsigned types have different ranges, and why the correct format specifier is important. I also learned to use `<limits.h>` rather than relying on floating-point `pow()` calculations for integer limits.

---

# Day 1 — Complete learning summary

## Concepts I can now explain

- What RISC-V is and what an ISA defines.
- The difference between ISA and microarchitecture.
- How an application becomes machine code.
- The role of a compiler, assembly and processor hardware.
- The difference between RTL, synthesis and physical design.
- The meaning of RV32, RV64, I, M, F and D.
- How a simple C loop works.
- The difference between native compilation and cross-compilation.
- What disassembly is and why it is useful.
- What Spike and the proxy kernel do.
- How binary values are represented using bits.
- The sizes of bytes, words and doublewords.
- The difference between signed and unsigned integers.
- How two's complement represents negative numbers.
- The maximum and minimum ranges of 64-bit integers.
- Why C format specifiers and integer types must match.

## Quick revision

1. What is an ISA?
2. How is ISA different from RTL?
3. What does RV64 indicate?
4. What do the RISC-V I, M, F and D extensions provide?
5. What is the difference between a native compiler and a cross-compiler?
6. What is the purpose of disassembly?
7. What is Spike?
8. How many bits are in a byte, word and doubleword?
9. How is `-2` represented in 8-bit two's complement?
10. What are the ranges of signed and unsigned 64-bit integers?
11. Why should `<limits.h>` be used to obtain integer limits?
12. Why must `printf()` format specifiers match the data type?

## Day 1 completion checklist

- [x] SK1 L1 — Training introduction
- [x] SK1 L2 — Application-to-hardware flow
- [x] SK1 L3 — RISC-V ISA fundamentals
- [x] SK2 L1 — C summation program
- [x] SK2 L2 — RISC-V compilation and disassembly
- [x] SK2 L3 — Spike simulation
- [x] SK3 L1 — Binary and unsigned representation
- [x] SK3 L2 — Signed numbers and two's complement
- [x] SK3 L3 — Data types and integer-limit lab

## Workshop attribution

**Program:** RISC-V Core Training  
**Trainer:** Dr. Gaurav Purohit, M.E., PhD (BITS Pilani)  
**Designation:** Principal Scientist, AITG, CSIR-CEERI, Pilani  
**Learning record:** Day 1

---

*Note: This README is a learning explanation based on the class screenshots and practical terminal captures. The compiler options and runtime commands should be checked against the exact workshop virtual machine before reuse on another system.*


---

## Documentation notes

- The five files `1000385099.jpg` through `1000385103.jpg` were intentionally excluded from this revised package.
- The remaining selected lesson diagrams and terminal captures are stored in the local `images/` folder and referenced using relative Markdown paths.
- This is a learning log, not a claim that a complete RISC-V CPU RTL implementation was built on Day 1.
