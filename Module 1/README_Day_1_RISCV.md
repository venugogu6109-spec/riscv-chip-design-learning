# RISC-V Core Training --- Day 1

> **Learning log \| Day 1 completed**\
> Focus: ISA fundamentals, RISC-V core requirements, software toolchain
> workflow, integer representation, and maximum/minimum integer limits.

------------------------------------------------------------------------

## 1. Day 1 learning objectives

By the end of Day 1, the aim is to understand:

-   What an Instruction Set Architecture (ISA) is and why it is the
    interface between software and hardware.
-   How a program moves from a high-level language to machine
    instructions executed by a processor.
-   The basic requirements and building blocks of a RISC-V processor
    core.
-   The role of Linux, GCC, a RISC-V cross-compiler, Spike, and the
    proxy kernel (`pk`).
-   How bits, bytes, words, and doublewords relate to RV32 and RV64.
-   How signed and unsigned integers are represented.
-   How two's complement represents negative integers.
-   How to write, compile, and run simple C programs for a RISC-V
    target.

## 2. ISA fundamentals

An **Instruction Set Architecture (ISA)** is the contract/interface
between software and the processor hardware. It defines the instructions
a processor understands, programmer-visible registers, data types,
memory access behavior, and other architectural rules.

A simplified software-to-hardware path is:

``` text
Application / C program
        |
        v
Compiler
        |
        v
Assembly instructions
        |
        v
Machine code (binary encoding)
        |
        v
RISC-V processor core
        |
        v
Hardware operations
```

The compiler translates C source code into instructions supported by the
target ISA. The processor implements those instructions in hardware.

### ISA versus microarchitecture

-   **ISA:** What instructions and architectural behavior software can
    rely on.
-   **Microarchitecture:** How a particular processor design implements
    that ISA internally (for example, its pipeline, execution units,
    caches, and control logic).

Different processor cores can implement the same ISA while having
different microarchitectures.

### RISC-V core requirements --- introductory view

A basic processor core needs architectural state and hardware capable of
carrying out the ISA:

-   **Program Counter (PC):** Holds the address of the instruction to
    fetch.
-   **Register file:** Holds programmer-visible general-purpose
    registers.
-   **Instruction fetch/decode:** Retrieves and interprets instructions.
-   **Execution unit / ALU:** Performs arithmetic, logic, and address
    calculations.
-   **Load/store unit:** Handles data transfers between registers and
    memory.
-   **Control logic:** Coordinates instruction execution and updates
    architectural state.

A real implementation also needs a memory/interface system,
reset/clocking, and a way to handle exceptions and interrupts according
to the design's scope.

## 3. RISC-V base ISA and extensions

RISC-V is a modular, open ISA. The base integer ISA is commonly
identified by XLEN:

-   **RV32:** 32-bit general-purpose integer registers.
-   **RV64:** 64-bit general-purpose integer registers.

Common extension letters introduced in this session:

  Extension   Purpose
  ----------- ----------------------------------------------
  `I`         Base integer instructions
  `M`         Integer multiplication and division
  `F`         Single-precision floating-point instructions
  `D`         Double-precision floating-point instructions

Examples:

-   `RV64I`: 64-bit base integer ISA.
-   `RV64IM`: RV64 base integer ISA plus multiplication/division.
-   `RV64IMFD`: RV64 integer ISA plus M, F, and D extensions.

**Important distinction:** RV64 means the general-purpose integer
register width is 64 bits. It does not mean every C data type is 64
bits.

## 4. Arithmetic operation categories

The introductory slide grouped arithmetic into four categories:

1.  Integer addition.
2.  Floating-point addition.
3.  Integer multiplication/division.
4.  Floating-point multiplication/division.

The base integer ISA supports integer arithmetic. The `M` extension adds
integer multiplication and division instructions. Floating-point
operations are provided by the `F` and `D` extensions.

Floating-point arithmetic is different from integer arithmetic because
it represents values with a sign, exponent, and significand and can
represent fractional values.

## 5. Bits, bytes, words, and doublewords

  Unit                                       Size
  --------------------------- -------------------
  Bit                              1 binary digit
  Byte                                     8 bits
  Word (RISC-V terminology)     32 bits = 4 bytes
  Doubleword                    64 bits = 8 bytes

In an RV64 environment, a doubleword is 64 bits.

A 64-bit pattern contains 64 binary digits. Its interpretation depends
on whether the value is treated as signed or unsigned.

## 6. Unsigned and signed integer representation

### Unsigned 64-bit integer

All 64 bits contribute to the non-negative value:

\[ 0  `\text{to}`{=tex} 2\^{64}-1 \]

Maximum:

\[ 2\^{64}-1 = 18,446,744,073,709,551,615 \]

### Signed 64-bit integer

RISC-V uses two's-complement representation for signed integer values.

Range:

\[ -2\^{63}  `\text{to}`{=tex} 2\^{63}-1 \]

-   Minimum: `-9,223,372,036,854,775,808`
-   Maximum: `9,223,372,036,854,775,807`

For a signed two's-complement value, the most significant bit (MSB) has
negative weight. An MSB of `0` indicates a non-negative value; an MSB of
`1` indicates a negative value.

### Example: representing -2 in 64 bits

Start with positive 2:

``` text
0000000000000000000000000000000000000000000000000000000000000010
```

1.  Invert every bit:

``` text
1111111111111111111111111111111111111111111111111111111111111101
```

2.  Add 1:

``` text
1111111111111111111111111111111111111111111111111111111111111110
```

This is the 64-bit two's-complement representation of `-2`.

**Rule:** Two's complement = invert all bits + 1.

### Understanding the bit weights

For a 64-bit signed value, the MSB has weight (-2\^{63}), and the
remaining bits have positive weights (2\^{62}) down to (2\^0).

For an unsigned value, all bit weights are positive: (2\^{63}) down to
(2\^0).

## 7. C integer data types and format specifiers

The training slide used the following table for the RV64 Linux-style
environment shown in the lab:

  C data type                  Typical size in this environment `printf` format
  -------------------------- ---------------------------------- -----------------
  `unsigned int`                                        4 bytes `%u`
  `int`                                                 4 bytes `%d`
  `unsigned long long int`                              8 bytes `%llu`
  `long long int`                                       8 bytes `%lld`

-   `int` is signed unless declared `unsigned`.
-   `unsigned int` stores values from zero upward.
-   `long long int` stores signed integer values.
-   `unsigned long long int` stores unsigned integer values.

The exact sizes of C types are determined by the implementation and ABI.
The sizes above match the environment discussed in this lab; use
`sizeof(type)` to verify on another system.

## 8. Practical lab: finding the highest and lowest signed values

### Program: `signedHighest.c`

A reliable way to obtain the limits is to use the constants from
`<limits.h>` rather than calculating powers with `pow()`.

``` c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    printf("Highest signed long long int: %lld\n", LLONG_MAX);
    printf("Lowest signed long long int: %lld\n", LLONG_MIN);

    return 0;
}
```

Expected output on a system with 64-bit `long long`:

``` text
Highest signed long long int: 9223372036854775807
Lowest signed long long int: -9223372036854775808
```

### Explanation

-   `stdio.h` provides `printf()`.
-   `limits.h` provides standard integer limit macros.
-   `LLONG_MAX` is the maximum value of `long long int`.
-   `LLONG_MIN` is the minimum value of `long long int`.
-   `%lld` is the `printf` conversion specifier for `long long int`.

## 9. Practical lab: finding the highest unsigned value

### Program: `unsignedHighest.c`

``` c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    unsigned long long int max = ULLONG_MAX;

    printf("Highest unsigned long long int: %llu\n", max);

    return 0;
}
```

Expected output on a system with 64-bit `unsigned long long`:

``` text
Highest unsigned long long int: 18446744073709551615
```

-   `ULLONG_MAX` gives the maximum value of `unsigned long long int`.
-   `%llu` prints an `unsigned long long int`.
-   Unsigned integers cannot represent negative values.

## 10. Why the `pow()` experiment can give unexpected results

The lab screenshots show experiments using expressions such as:

``` c
pow(2, 10)
pow(2, 63)
pow(2, 127)
```

`pow()` from `<math.h>` returns a floating-point `double`.
Floating-point values cannot represent every large integer exactly.
Converting a floating-point result outside the destination integer
type's range is not a safe way to calculate integer limits and can
produce undefined behavior.

For this reason:

-   Use `<limits.h>` macros for standard C integer limits.
-   Avoid using `pow()` to calculate maximum integer values.
-   Avoid casting a large value to `int` when the target variable is
    `long long int`; the cast still happens to `int` first and can
    truncate or produce an implementation-dependent result.

## 11. Toolchain workflow used in the workshop

The lab workflow was:

``` text
Write C source
    |
    v
Compile with RISC-V GCC
    |
    v
Create RISC-V executable
    |
    v
Run with Spike + proxy kernel
    |
    v
Observe terminal output
```

### Tools

  -----------------------------------------------------------------------
  Tool                                Role
  ----------------------------------- -----------------------------------
  Linux terminal                      Run commands and manage files

  Vim                                 Create/edit C source files

  RISC-V GCC                          Compile source code for a RISC-V
                                      target

  Spike                               RISC-V ISA simulator

  Proxy kernel (`pk`)                 Runtime support used with Spike for
                                      suitable Linux-style test programs
  -----------------------------------------------------------------------

### Commands shown in the lab

Open or create a source file:

``` bash
vim signedHighest.c
```

Compile (the exact target options must match the installed compiler and
runtime):

``` bash
riscv64-unknown-elf-gcc -O2 -march=rv64i -mabi=lp64 \
    -o signedHighest.elf signedHighest.c
```

Run with Spike and proxy kernel, when the executable/toolchain are
compatible:

``` bash
spike pk signedHighest.elf
```

The screenshots also showed the `-Ofast` optimization option. For
learning and debugging, `-O0` or `-O2` is generally easier to reason
about. The compiler, ABI, ISA options, and runtime must be compatible;
some bare-metal `unknown-elf` toolchains are not configured to produce
programs that run with `pk`.

### What happens in each stage?

1.  **Vim:** You write and save the C source file.
2.  **Compiler:** GCC translates the C program into instructions for the
    selected RISC-V target.
3.  **Executable:** The output file contains code in a format understood
    by the target execution environment.
4.  **Spike:** The simulator models the RISC-V instruction set while
    executing the program.
5.  **Proxy kernel:** For supported test programs, `pk` provides basic
    environment services such as program startup and system-call
    handling.

## 12. Additional Day 1 software-toolchain exercise: summation

An earlier Day 1 exercise introduced a simple C summation program and
the native-versus-RISC-V compile/run workflow.

Example source (`sum1ton.c`):

``` c
#include <stdio.h>

int main(void)
{
    int n, sum = 0;

    printf("Enter n: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
        sum += i;

    printf("Sum from 1 to %d = %d\n", n, sum);
    return 0;
}
```

Example values discussed:

-   Sum from 1 to 9 = `45`
-   Sum from 1 to 100 = `5050`

Native compile/run example:

``` bash
gcc sum1ton.c -o lab_1
./lab_1
```

RISC-V cross-compile/run example from the workshop flow:

``` bash
riscv64-unknown-elf-gcc -o lab_1_riscv sum1ton.c
spike pk lab_1_riscv
```

As with the other lab, use compiler options and a runtime compatible
with the installed RISC-V toolchain.

## 13. Day 1 key takeaways

-   ISA is the software/hardware contract.
-   RISC-V is modular: base ISA plus optional extensions.
-   RV64 has 64-bit general-purpose integer registers.
-   A byte is 8 bits; a RISC-V word is 32 bits; a doubleword is 64 bits.
-   Signed integers use two's complement.
-   Unsigned 64-bit values range from 0 to (2\^{64}-1).
-   Signed 64-bit values range from (-2\^{63}) to (2\^{63}-1).
-   C format specifiers must match the argument type.
-   Integer limits should be obtained with `<limits.h>`.
-   Cross-compilation targets RISC-V; Spike simulates the target ISA.

## 14. Quick revision questions

1.  What is an ISA, and why is it called an interface between software
    and hardware?
2.  What is the difference between ISA and microarchitecture?
3.  What does RV64 indicate?
4.  What are the roles of the `I`, `M`, `F`, and `D` extensions?
5.  How many bits are in a byte, word, and doubleword?
6.  What is the difference between signed and unsigned integers?
7.  How do you obtain the two's-complement representation of a negative
    number?
8.  What are the ranges of signed and unsigned 64-bit integers?
9.  What are the format specifiers for `long long int` and
    `unsigned long long int`?
10. What are the roles of RISC-V GCC, Spike, and `pk`?

## 15. Day 1 completion checklist

-   [x] ISA and RISC-V fundamentals introduced
-   [x] Software-to-hardware compilation flow
-   [x] RISC-V core building blocks
-   [x] RISC-V base ISA and extension overview
-   [x] Integer and floating-point operation categories
-   [x] Bits, bytes, words, and doublewords
-   [x] Signed and unsigned integer representation
-   [x] Two's-complement representation
-   [x] C integer types and format specifiers
-   [x] Signed maximum/minimum practical
-   [x] Unsigned maximum practical
-   [x] Linux, Vim, RISC-V GCC, Spike, and `pk` workflow
-   [x] Summation cross-compilation exercise reviewed

------------------------------------------------------------------------

## Workshop attribution

**Program:** RISC-V / Chip Design Training\
**Trainer:** Dr. Gaurav Purohit, M.E., PhD (BITS Pilani)\
**Designation:** Principal Scientist, AITG, CSIR-CEERI, Pilani\
**Day:** 1

*These notes consolidate the Day 1 topics and the practical screenshots
shared during the training. Confirm exact compiler/runtime flags against
the workshop virtual machine before reusing commands on another setup.*

------------------------------------------------------------------------

## Screenshots and visual references

The following images are included in the `images/` folder. They are
referenced here using relative paths so they render when this folder is
uploaded to GitHub.

### ISA and integer representation

![ISA fundamentals](images/isa-fundamentals.jpg)

![Integer representation
overview](images/integer-representation-overview.jpg)

![Signed and unsigned
representation](images/signed-unsigned-representation.jpg)

![Two's complement example](images/twos-complement-example.jpg)

![RISC-V basics and data
widths](images/riscv-basics-and-data-widths.jpg)

![Signed number example](images/signed-number-example.jpg)

### C data types and practical lab

![Integer data types and format
specifiers](images/integer-data-types.png)

![Signed integer practical](images/signed-integer-lab.png)

![Unsigned integer practical](images/unsigned-integer-lab.png)

![Terminal output experiments](images/terminal-output-experiments.png)
