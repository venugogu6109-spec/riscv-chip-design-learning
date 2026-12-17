# L3 – Course Content: RISC-V Instructions, Extensions, and ABI

## Lesson overview

This lesson connects RISC-V assembly listings with the instruction categories and conventions used by real programs. It covers:

1. Pseudo-instructions and how assemblers expand them.
2. Base integer instructions in RV64I.
3. The multiply/divide extension RV64M.
4. Floating-point extensions, including single- and double-precision operations.
5. Register use, memory allocation, stack pointer, and the Application Binary Interface (ABI).

The images compare compiler-generated disassembly and highlight instruction patterns. Exact instruction sequences can vary with compiler version, optimization level, target architecture, ABI, and source code.

---

## Image 1 – Pseudo-instructions in compiler-generated assembly

![Pseudo-instructions in disassembly](images/01-pseudo-instructions-disassembly-comparison.webp)

### What the image shows

The image compares C source code with two RISC-V disassembly listings. Several assembly mnemonics are highlighted, including `mv`, `li`, and `ret`. These are common RISC-V **pseudo-instructions**.

A pseudo-instruction is a convenient assembly-language alias. It is accepted by the assembler, but it may be translated into one or more real instructions from the ISA.

### Examples

```asm
mv   a0, a1
li   a0, 10
ret
```

Typical expansions include:

```asm
mv a0, a1       # becomes: addi a0, a1, 0
li a0, 10       # becomes: addi a0, zero, 10
ret             # becomes: jalr zero, 0(ra)
```

These are common forms for the shown operands. `li` may require multiple instructions for constants that cannot fit in one immediate field.

### Why are pseudo-instructions useful?

- They make assembly easier to read and write.
- They provide familiar operations without requiring the programmer to remember every encoding detail.
- The assembler handles the translation to actual ISA instructions.

**Important:** Pseudo-instructions are assembler conveniences. The processor executes the real machine instructions produced by the assembler, not the pseudo-instruction text itself.

---

## Image 2 – Comparing pseudo-instructions with their expanded forms

![Pseudo-instruction examples and corresponding machine instructions](images/02-pseudo-instructions-expanded.webp)

This image further highlights the difference between convenient assembly aliases and the real instructions used by the processor.

### Common examples

| Pseudo-instruction | Meaning | Typical real-instruction form |
|---|---|---|
| `mv rd, rs` | Copy a register value | `addi rd, rs, 0` |
| `li rd, imm` | Load a constant | One or more instructions, depending on the constant |
| `ret` | Return from a function | `jalr zero, 0(ra)` |
| `nop` | Do nothing | `addi zero, zero, 0` |

### Example: register copy

```asm
mv a0, a1
```

This copies the value in `a1` into `a0`. A common expansion is:

```asm
addi a0, a1, 0
```

The immediate value is zero, so the operation adds zero to the source register and writes the result to the destination.

### Example: return from a function

```asm
ret
```

The return address is held in `ra` (`x1`). The underlying jump-register operation transfers control to that address:

```asm
jalr zero, 0(ra)
```

The destination is `zero`, so the return address is not saved again.

### Key takeaway

When reading compiler output, do not assume every mnemonic is a separate hardware instruction. Learn to recognize pseudo-instructions and their underlying encodings.

---

## Image 3 – Base integer instructions: RV64I

![Base integer instructions RV64I](images/03-base-integer-instructions.webp)

### What is RV64I?

`RV64I` is the 64-bit base integer instruction set of RISC-V.

- `RV`: RISC-V.
- `64`: the integer register width is 64 bits.
- `I`: the base integer instruction set.

RV64I provides the essential integer operations needed by general-purpose programs.

### Main instruction groups

**1. Arithmetic and logical operations**

Examples include:

```asm
add  a0, a1, a2
sub  a0, a1, a2
addi a0, a1, 5
and  a0, a1, a2
or   a0, a1, a2
xor  a0, a1, a2
```

**2. Shift operations**

Examples include `sll`, `srl`, and `sra`, which perform logical left, logical right, and arithmetic right shifts.

**3. Load and store operations**

Examples for RV64 include:

```asm
ld   a0, 0(sp)    # load 64 bits
sd   a0, 0(sp)    # store 64 bits
lw   a0, 0(sp)    # load 32 bits and sign-extend
sw   a0, 0(sp)    # store 32 bits
```

**4. Branch and jump operations**

Examples include `beq`, `bne`, `blt`, `bge`, `jal`, and `jalr`. They support conditions, loops, and function calls.

**5. Upper-immediate operations**

`lui` and `auipc` help construct constants and addresses.

### Registers

RV64I has 32 integer registers, `x0` through `x31`.

- `x0` is the constant-zero register.
- `sp` is the stack pointer (`x2`).
- `ra` is the return-address register (`x1`).
- `a0`–`a7` are commonly used for function arguments and return values under the standard ABI.
- `t` registers are temporaries.
- `s` registers are saved registers.

The ABI gives conventional names and roles to the architectural registers.

---

## Image 4 – Floating-point instructions and extension families

![Floating-point instructions and RISC-V extensions](images/04-floating-point-and-multiply-extensions.webp)

### RISC-V uses modular extensions

The base integer ISA can be combined with optional extensions. The image highlights integer, multiply, and floating-point instruction groups.

### RV64I – Base integer instructions

Provides the base 64-bit integer operations described in the previous section.

### RV64M – Multiply and divide extension

Adds integer multiplication and division instructions. Examples include `mul`, `mulh`, `mulhu`, `div`, `divu`, `rem`, and `remu`.

### Floating-point extensions

The standard floating-point extensions include:

- `F`: single-precision floating-point operations (32-bit values).
- `D`: double-precision floating-point operations (64-bit values).

Examples of floating-point instructions include:

```asm
fadd.s  fa0, fa1, fa2
fsub.s  fa0, fa1, fa2
fmul.s  fa0, fa1, fa2
fdiv.s  fa0, fa1, fa2

fadd.d  fa0, fa1, fa2
fmul.d  fa0, fa1, fa2
```

The `.s` suffix identifies single precision; `.d` identifies double precision.

### Register note

Floating-point registers are conventionally named `f0`–`f31`; ABI aliases include `ft`, `fs`, and `fa` names. The exact use of these registers is governed by the ABI.

**Important:** An instruction is available only when the processor and selected toolchain target support the relevant extension. For example, floating-point instructions require the appropriate floating-point ISA extension.

---

## Image 5 – Multiply and divide extension: RV64M

![RV64M multiply extension](images/05-integer-multiply-extension-rv64m.webp)

### What does the M extension add?

The `M` extension adds integer multiplication and division operations to the base integer ISA.

Common instructions include:

| Instruction | Purpose |
|---|---|
| `mul` | Low XLEN bits of the product |
| `mulh` | High half of signed × signed product |
| `mulhu` | High half of unsigned × unsigned product |
| `mulhsu` | High half of signed × unsigned product |
| `div` | Signed division |
| `divu` | Unsigned division |
| `rem` | Signed remainder |
| `remu` | Unsigned remainder |

For RV64, XLEN is 64 bits.

### Simple example

```asm
li   t0, 12
li   t1, 4
mul  t2, t0, t1
```

The result in `t2` is 48.

### Division example

```asm
li   t0, 20
li   t1, 6
div  t2, t0, t1
rem  t3, t0, t1
```

For signed integer operands, the quotient is 3 and the remainder is 2.

### Why does this extension matter?

Multiplication and division are common in:
- arithmetic-heavy applications,
- signal processing,
- scientific calculations,
- address and index calculations,
- embedded control algorithms.

The M extension is separate from the base I extension, so a processor implementation may support RV64I without supporting M.

---

## Image 6 – ABI, register use, and stack-related instructions

![ABI register conventions and stack-related assembly](images/06-abi-register-and-stack-conventions.webp)

### What is an ABI?

ABI stands for **Application Binary Interface**. It defines conventions that allow separately compiled software components to work together.

A RISC-V ABI specifies items such as:
- which registers carry function arguments,
- where return values are placed,
- which registers a called function must preserve,
- how the stack is used,
- data type sizes and alignment,
- object and executable conventions.

### Common integer-register conventions

| Register alias | Register | Typical ABI role |
|---|---:|---|
| `zero` | `x0` | Always reads as zero |
| `ra` | `x1` | Return address |
| `sp` | `x2` | Stack pointer |
| `gp` | `x3` | Global pointer |
| `tp` | `x4` | Thread pointer |
| `t0`–`t6` | `x5`–`x7`, `x28`–`x31` | Temporaries |
| `s0`–`s11` | `x8`–`x9`, `x18`–`x27` | Saved registers |
| `a0`–`a7` | `x10`–`x17` | Arguments; `a0`/`a1` also return values |

### Caller-saved and callee-saved

- **Caller-saved registers:** a function that needs a value after calling another function must preserve it itself.
- **Callee-saved registers:** a function that uses these registers must restore their original values before returning.

This convention prevents one function from unexpectedly destroying another function's important data.

### Function calls

A function call commonly uses `jal` or `jalr` to transfer control and save a return address. The `ra` register stores that return address.

---

## Image 7 – Memory allocation and the stack pointer

![Memory allocation and stack pointer](images/07-stack-pointer-memory-allocation.webp)

### What is the stack?

The stack is a memory region used to manage function-call data. It commonly holds:
- local variables that need stack storage,
- saved registers,
- return-related data,
- temporary values,
- stack-passed arguments when required.

### Stack pointer

The stack pointer is register `sp` (`x2`). It points to the current stack position.

On standard RISC-V ABIs, the stack grows toward lower memory addresses. A function may reserve stack space by subtracting from `sp`.

Example:

```asm
addi sp, sp, -32
```

This reserves 32 bytes of stack space.

When the function has finished using that space, it restores the stack pointer:

```asm
addi sp, sp, 32
```

### Saving and restoring registers

A function may save registers to its stack frame:

```asm
sd ra, 24(sp)
sd s0, 16(sp)
```

Later, it can restore them:

```asm
ld ra, 24(sp)
ld s0, 16(sp)
```

These are RV64 examples using 64-bit loads and stores. RV32 code commonly uses `sw` and `lw` for 32-bit register values.

### Stack alignment

The standard RISC-V ABI requires the stack pointer to be aligned at procedure-call boundaries. Common standard ABIs require 16-byte alignment. Compiler-generated code follows the ABI rules for the selected target.

### Why does stack management matter?

Correct stack management allows nested function calls, local storage, and register preservation to work reliably. Incorrect stack adjustments can corrupt data or cause program failures.

---

## Complete lesson connection

```text
C source program
      |
      v
Compiler
      |
      v
RISC-V assembly
      |
      +--> Pseudo-instructions
      |        |
      |        v
      |   Assembler expansion
      |
      +--> RV64I base integer instructions
      |
      +--> RV64M multiply/divide instructions
      |
      +--> F/D floating-point instructions
      |
      v
Machine-code instructions
      |
      v
Execution under the RISC-V ISA
      |
      v
ABI conventions support function calls,
register use, arguments, return values,
and stack management
```

## Key terms

| Term | Meaning |
|---|---|
| Pseudo-instruction | Assembly alias expanded by the assembler |
| RV64I | 64-bit base integer instruction set |
| RV64M | Multiply/divide extension for RV64 |
| F extension | Single-precision floating-point instructions |
| D extension | Double-precision floating-point instructions |
| ABI | Binary-level conventions for interoperability |
| `ra` | Return-address register |
| `sp` | Stack-pointer register |
| Caller-saved | Register values the caller must preserve if needed |
| Callee-saved | Register values the called function must restore if it uses them |
| Stack frame | Per-function area of stack memory |

## Learning outcomes

After this lesson, I should be able to:

1. Explain what a RISC-V pseudo-instruction is and why assemblers expand it.
2. Recognize common pseudo-instructions such as `mv`, `li`, and `ret`.
3. Describe the role of the RV64I base integer instruction set.
4. Identify the purpose of the RV64M multiply/divide extension.
5. Distinguish single-precision and double-precision floating-point instructions.
6. Explain the purpose of the RISC-V ABI and common register conventions.
7. Describe how the stack pointer is adjusted and how registers are saved and restored.

## Personal learning summary

In this lesson, I learned how to read common RISC-V assembly patterns more confidently. I understood that pseudo-instructions such as `mv`, `li`, and `ret` are assembler conveniences that expand into real instructions. I reviewed the RV64I base instruction set, the RV64M multiply/divide extension, and the F/D floating-point extensions. I also learned how the ABI defines register roles and how the stack pointer supports function calls, local storage, and register preservation.

---

## Repository structure

Keep this README and its images folder together:

```text
L3-Course-Content/
├── README.md
└── images/
    ├── 01-pseudo-instructions-disassembly-comparison.webp
    ├── 02-pseudo-instructions-expanded.webp
    ├── 03-base-integer-instructions.webp
    ├── 04-floating-point-and-multiply-extensions.webp
    ├── 05-integer-multiply-extension-rv64m.webp
    ├── 06-abi-register-and-stack-conventions.webp
    └── 07-stack-pointer-memory-allocation.webp
```

The image references are relative paths. GitHub will display the images when the `images` folder is uploaded alongside this README.
