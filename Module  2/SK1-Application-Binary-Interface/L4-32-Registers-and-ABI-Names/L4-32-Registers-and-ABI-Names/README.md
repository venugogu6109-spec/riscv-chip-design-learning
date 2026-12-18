# L4 – 32 Registers and ABI Names

## Learning objectives

This lesson explains how the RISC-V integer register file is organized, how assembly instructions refer to registers, and how the Application Binary Interface (ABI) gives registers readable names and standard roles.

By the end, you should understand:

- Why RV64 has 32 integer registers, each 64 bits wide.
- Why a register number needs 5 bits.
- How I-type, R-type, and S-type instructions use register fields.
- What the ABI names `zero`, `ra`, `sp`, `a0`, `t0`, and `s0` mean.
- The difference between caller-saved and callee-saved registers.
- The basic relationship between bits, bytes, words, and doublewords.

---

## 1. RV64I base integer instructions and instruction formats

![RV64I instruction formats](images/01-rv64i-base-integer-instruction-formats.webp)

The slide connects the three instructions from the previous lesson with their instruction formats:

```asm
ld  x8, 16(x23)   # I-type: load
add x8, x24, x8   # R-type: register-register addition
sd  x8, 8(x23)    # S-type: store
```

The base integer instruction set for 64-bit RISC-V is called **RV64I**:

- `RV`: RISC-V.
- `64`: the integer register width is 64 bits.
- `I`: the base integer instruction set.

The three formats shown are:

| Format | Typical use in this lesson | Main feature |
|---|---|---|
| I-type | `ld` | Has an immediate field, one source register and a destination register |
| R-type | `add` | Has two source registers and a destination register |
| S-type | `sd` | Has two register fields and a split immediate for the memory offset |

All three instructions are 32 bits long in the standard instruction encoding shown in the slide. The fields tell the processor which operation to perform and which registers or immediate values to use.

---

## 2. Comparing I-type, R-type, and S-type

![I-type, R-type and S-type formats](images/02-i-r-s-instruction-format-comparison.webp)

### I-type

```text
imm[11:0] | rs1 | funct3 | rd | opcode
```

- `rs1`: source/base register.
- `rd`: destination register.
- `imm`: constant value encoded in the instruction.

Example:

```asm
ld x8, 16(x23)
```

The processor adds the immediate offset to the contents of `x23`, reads memory at that effective address, and writes the loaded value into `x8`.

### R-type

```text
funct7 | rs2 | rs1 | funct3 | rd | opcode
```

- `rs1` and `rs2`: source registers.
- `rd`: destination register.
- `funct7` and `funct3`: help identify the exact operation.

Example:

```asm
add x8, x24, x8
```

The processor adds the contents of `x24` and `x8`, then writes the result to `x8`.

### S-type

```text
imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode
```

- `rs1`: base-address register.
- `rs2`: register containing the data to store.
- The immediate offset is split between two fields.

Example:

```asm
sd x8, 8(x23)
```

The processor calculates the address using `x23 + 8` and stores the 64-bit value from `x8` at that memory location.

**Important:** `rs1`, `rs2`, and `rd` are fields in the machine instruction. They identify registers; they are not themselves register values.

---

## 3. Register fields and instruction encoding

![Register fields across instruction formats](images/03-register-fields-across-instruction-formats.webp)

A standard 32-bit RISC-V instruction uses 5-bit fields to identify integer registers.

Why 5 bits?

\[
2^5 = 32
\]

Five bits can encode 32 different values, from 0 through 31. Therefore, the register identifiers are:

```text
x0, x1, x2, ... x30, x31
```

The common register fields are:

| Field | Meaning |
|---|---|
| `rd` | Destination register |
| `rs1` | First source register |
| `rs2` | Second source register |

For example:

```asm
add x8, x24, x8
```

- `rd = x8`
- `rs1 = x24`
- `rs2 = x8`

The instruction format determines where each field appears in the 32-bit instruction.

---

## 4. RV64 data widths and 64-bit patterns

![Data widths and 64-bit patterns](images/04-rv64-data-widths-and-64-bit-patterns.webp)

The slide introduces common data sizes:

| Unit | Size |
|---|---:|
| Bit | 1 binary digit: 0 or 1 |
| Byte | 8 bits |
| Word | 32 bits = 4 bytes |
| Doubleword | 64 bits = 8 bytes = 2 words |

A 64-bit register can hold 64 binary digits.

### How many patterns can 64 bits represent?

Each bit has two possible values: 0 or 1.

For \(n\) bits, the total number of bit patterns is:

\[
2^n
\]

For 64 bits:

\[
2^{64} = 18,446,744,073,709,551,616
\]

For an unsigned 64-bit value, the range is:

\[
0 \text{ to } 2^{64}-1
\]

That is:

```text
0 to 18,446,744,073,709,551,615
```

The same 64-bit pattern can represent a different value depending on how software interprets it, such as unsigned integer, signed integer, or a bit pattern.

### Smaller examples

| Number of bits | Number of patterns | Unsigned range |
|---:|---:|---:|
| 2 | \(2^2 = 4\) | 0 to 3 |
| 3 | \(2^3 = 8\) | 0 to 7 |
| 4 | \(2^4 = 16\) | 0 to 15 |
| 64 | \(2^{64}\) | 0 to \(2^{64}-1\) |

---

## 5. Application Binary Interface (ABI)

![RISC-V ABI register convention table](images/05-riscv-abi-register-convention-table.webp)

The **Application Binary Interface (ABI)** defines conventions that allow separately compiled software components to work together. For RISC-V, it gives the integer registers standard names and defines their usual roles.

Assembly can use hardware register numbers such as `x10`, or ABI names such as `a0`.

### Integer register ABI names

| Register | ABI name | Common role |
|---|---|---|
| `x0` | `zero` | Always reads as zero; writes are ignored |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x3` | `gp` | Global pointer |
| `x4` | `tp` | Thread pointer |
| `x5–x7` | `t0–t2` | Temporary registers |
| `x8` | `s0` / `fp` | Saved register; may be used as frame pointer |
| `x9` | `s1` | Saved register |
| `x10–x11` | `a0–a1` | Function arguments and return values |
| `x12–x17` | `a2–a7` | Function arguments |
| `x18–x27` | `s2–s11` | Saved registers |
| `x28–x31` | `t3–t6` | Temporary registers |

The names make assembly easier to read. For example, `sp` communicates the stack-pointer role more clearly than `x2`.

### Important register roles

- `zero` (`x0`): permanently reads as zero.
- `ra` (`x1`): holds the return address for a function call.
- `sp` (`x2`): points to the current stack location.
- `a0–a7`: carry function arguments; `a0` and `a1` are also used for return values.
- `t0–t6`: temporary values; a called function may overwrite them.
- `s0–s11`: saved registers; a function that uses them must preserve their incoming values.

---

## 6. Caller-saved and callee-saved registers

The ABI convention helps functions cooperate without accidentally losing values.

### Caller-saved

The calling function (caller) must save a value if it needs that value to remain available after calling another function.

Common caller-saved integer registers:

- `ra` (`x1`) in the standard calling convention context.
- `a0–a7` (`x10–x17`).
- `t0–t6` (`x5–x7`, `x28–x31`).

### Callee-saved

If the called function (callee) uses a callee-saved register, it must restore that register to its original value before returning.

Callee-saved integer registers:

- `s0–s11` (`x8–x9`, `x18–x27`).
- `sp` (`x2`) is also expected to be restored to its entry value when the function returns.

### Simple example

Suppose the main function has an important value in `t0` and calls another function. Since `t0` is caller-saved, the main function must save it before the call if it needs the value afterward.

If the called function wants to use `s1`, it must preserve and restore the previous value of `s1`.

**Remember:** caller-saved and callee-saved describe who is responsible for preserving a register's value across a function call.

---

## 7. Register file overview

![Register roles and register file](images/06-register-roles-and-register-file.webp)

RV64 has 32 general-purpose integer registers, identified as `x0` through `x31`. Each integer register is 64 bits wide.

The register number and ABI name are two ways of referring to the same hardware register:

```text
x10 = a0
x2  = sp
x1  = ra
x8  = s0 / fp
```

The ABI name does not create an extra register. It is simply a conventional name for the existing register.

---

## 8. Small assembly examples using ABI names

### Add two function arguments

```asm
add a0, a0, a1
```

This adds the values in `a0` and `a1`, and places the result in `a0`. Since `a0` is also the first return-value register, this is a common pattern for a simple function.

### Use a temporary register

```asm
add t0, a0, a1
```

The result is stored in `t0`. Because `t0` is caller-saved, a function must not assume its value survives a call to another function.

### Stack pointer

```asm
addi sp, sp, -16
```

This subtracts 16 from the stack pointer, reserving 16 bytes of stack space in a typical downward-growing stack. A real function must follow the ABI's stack alignment and save/restore requirements.

---

## 9. Key learning outcomes

- RV64I is the 64-bit base integer instruction set.
- RV64 provides 32 integer registers: `x0` to `x31`.
- Each integer register is 64 bits wide.
- A 5-bit field identifies one of 32 registers.
- `rd`, `rs1`, and `rs2` identify destination and source registers.
- I-type, R-type, and S-type instructions place these fields differently.
- ABI names provide standard readable names for hardware registers.
- `zero`, `ra`, `sp`, `a0`, `t0`, and `s0` have important conventional roles.
- Caller-saved and callee-saved rules define who preserves register values across function calls.

---

## 10. Self-check questions

1. How many integer registers are available in RV64?
2. Why are 5 bits enough to identify all 32 registers?
3. What is the ABI name of `x1`?
4. What is the purpose of `sp`?
5. Which registers are used for function arguments?
6. What is the difference between caller-saved and callee-saved registers?
7. How many bits are in a doubleword?
8. How many possible bit patterns can 64 bits represent?
9. Which instruction format contains `rs2` and `funct7`?
10. Does `a0` represent a separate register from `x10`?

---

*Training note: This README expands the six supplied class screenshots into a study reference. Register conventions follow the standard RISC-V integer calling convention; individual platforms may define additional ABI details.*
