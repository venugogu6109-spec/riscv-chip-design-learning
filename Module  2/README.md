# Day 02 – ABI and Basic Verification

## Training overview

**Day 2 focus:** Application Binary Interface (ABI), RISC-V function calls, and the fundamentals of verifying a RISC-V processor using simulation tools.

The day is organized into three skill sections:

- **SK1 – ABI fundamentals**
  - L1: Introduction to ABI
  - L2: Doubleword memory allocation
  - L3: Load, add, and store operations
  - L4: Thirty-two RISC-V registers and their ABI names
- **SK2 – ABI function calls**
  - L1: Assembly program to calculate the sum from 1 to N
  - L2: Assembly function call
  - L3: C function-call simulation
- **SK3 – Basic Icarus Verilog verification**
  - L1: Run a C program on a RISC-V CPU

---

## 1. SK1 – ABI fundamentals

### 1.1 What is an ABI?

ABI stands for **Application Binary Interface**. It defines the low-level rules that allow separately compiled software components to work together.

An ABI specifies matters such as:

- How function arguments are passed.
- Where a function places its return value.
- Which registers a function must preserve.
- How the stack is used.
- Data type sizes, alignment, and calling conventions.
- How compiled program components interact at the binary level.

### ISA, ABI, API, and RTL

These terms describe different layers:

| Term | Full form | Purpose |
|---|---|---|
| ISA | Instruction Set Architecture | Defines the instructions supported by a processor. |
| ABI | Application Binary Interface | Defines binary-level conventions between compiled components. |
| API | Application Programming Interface | Defines how software components are used at source-code level. |
| RTL | Register Transfer Level | Describes hardware behavior using a hardware description language such as Verilog. |

**Key distinction:** The ISA defines what instructions the processor understands; the ABI defines conventions that software follows when using that ISA.

### 1.2 Doubleword memory allocation

In RV64, a doubleword is 64 bits, or 8 bytes.

\[
1\text{ doubleword}=64\text{ bits}=8\text{ bytes}
\]

Memory is byte-addressable: each byte has its own address. A doubleword occupies eight consecutive byte addresses.

Example:

| Address | Stored byte |
|---|---|
| `0x1000` | Byte 0 |
| `0x1001` | Byte 1 |
| `0x1002` | Byte 2 |
| `0x1003` | Byte 3 |
| `0x1004` | Byte 4 |
| `0x1005` | Byte 5 |
| `0x1006` | Byte 6 |
| `0x1007` | Byte 7 |

A naturally aligned 64-bit doubleword commonly begins at an address divisible by 8.

### 1.3 Load, add, and store

A processor commonly performs the following sequence when processing data in memory:

1. Load data from memory into a register.
2. Perform an arithmetic or logical operation.
3. Store the result back to memory if required.

Important RV64I instructions:

| Instruction | Meaning |
|---|---|
| `ld rd, offset(rs1)` | Load a 64-bit doubleword from memory. |
| `lw rd, offset(rs1)` | Load a 32-bit word and sign-extend it to 64 bits. |
| `sd rs2, offset(rs1)` | Store a 64-bit doubleword to memory. |
| `addi rd, rs1, imm` | Add an immediate value to a register. |
| `add rd, rs1, rs2` | Add two register values. |

Example:

```asm
ld   t0, 0(a0)       # Load a doubleword from memory
ld   t1, 8(a0)       # Load the next doubleword
add  t2, t0, t1      # Add the values
sd   t2, 16(a0)      # Store the result
```

**Explanation:**

- `a0` contains the base address.
- `0(a0)` refers to the memory location at the base address.
- `8(a0)` refers to the location eight bytes after the base address.
- `t0` and `t1` hold loaded values.
- `t2` holds the sum.
- `sd` writes the 64-bit result to memory.

### 1.4 RISC-V registers and ABI names

RISC-V has 32 integer registers, `x0` through `x31`. ABI names describe their conventional roles.

| Register | ABI name | Conventional role |
|---|---|---|
| `x0` | `zero` | Constant zero |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x3` | `gp` | Global pointer |
| `x4` | `tp` | Thread pointer |
| `x5`–`x7` | `t0`–`t2` | Temporary registers |
| `x8` | `s0` / `fp` | Saved register / frame pointer |
| `x9` | `s1` | Saved register |
| `x10`–`x11` | `a0`–`a1` | Function arguments / return values |
| `x12`–`x17` | `a2`–`a7` | Function arguments |
| `x18`–`x27` | `s2`–`s11` | Saved registers |
| `x28`–`x31` | `t3`–`t6` | Temporary registers |

#### Register convention groups

- **Zero register:** `zero` always reads as zero. Writes to it do not change its value.
- **Return address:** `ra` stores the address to return to after a function call.
- **Stack pointer:** `sp` points to the current stack location.
- **Argument registers:** `a0`–`a7` carry function arguments. `a0` and `a1` are also used for return values.
- **Temporary registers:** `t0`–`t6` may be overwritten by a called function.
- **Saved registers:** `s0`–`s11` must be preserved by a function that uses them; the function restores their original values before returning.

The ABI names make assembly easier to read than using only register numbers.

---

## 2. SK2 – ABI function calls

### 2.1 Assembly program: sum from 1 to N

The objective is to calculate:

\[
S=1+2+3+\cdots+N
\]

For example, when \(N=5\):

\[
S=1+2+3+4+5=15
\]

A loop-based assembly algorithm follows this logic:

```text
sum = 0
counter = 1

while counter <= N:
    sum = sum + counter
    counter = counter + 1

return sum
```

Example RISC-V assembly implementation:

```asm
# Input: a0 = N
# Output: a0 = sum from 1 through N

sum_to_n:
    li   t0, 1          # counter = 1
    li   t1, 0          # sum = 0

loop:
    blt  a0, t0, done   # if N < counter, exit
    add  t1, t1, t0     # sum += counter
    addi t0, t0, 1      # counter++
    j    loop

done:
    mv   a0, t1         # return value in a0
    ret
```

This is an illustrative implementation of the algorithm. The exact register allocation and instructions emitted by a compiler may differ.

### 2.2 Understanding an assembly function call

A function call transfers control from one section of a program to another.

The standard RISC-V calling convention uses:

- `a0`–`a7` for arguments.
- `a0` (and when needed `a1`) for return values.
- `ra` for the return address.
- `sp` for stack management.

A simplified call flow:

1. The caller places arguments in argument registers.
2. The caller executes a call instruction such as `jal`.
3. The processor records the return address in `ra`.
4. The called function performs its work.
5. The function places its return value in `a0`.
6. `ret` transfers control back to the caller.

Example:

```asm
li   a0, 5
jal  ra, sum_to_n
# Result is now in a0
```

### 2.3 C function-call simulation

A C program can call an assembly-language function when the function declaration, symbol name, argument types, return type, and ABI conventions agree.

Example C caller:

```c
#include <stdio.h>

extern int sum_to_n(int n);

int main(void) {
    int result = sum_to_n(5);
    printf("Sum from 1 to 5 is %d\n", result);
    return 0;
}
```

The `extern` declaration tells the compiler that the function is implemented in another translation unit, such as an assembly source file.

When compiled and linked correctly:

- The C compiler generates instructions for `main`.
- The assembly source provides `sum_to_n`.
- The linker connects the call to the assembly function.
- The function returns its result through `a0`.

**Important:** The C and assembly function signatures must match the selected RISC-V ABI.

---

## 3. SK3 – Basic Icarus Verilog verification

### 3.1 What is verification?

Verification checks whether a hardware design behaves according to its specification.

For a processor, verification can include checking:

- Instruction fetch and execution.
- Register updates.
- Arithmetic and logical operations.
- Memory read and write behavior.
- Branches and jumps.
- Program output and termination behavior.

### 3.2 What is Icarus Verilog?

**Icarus Verilog** is an open-source Verilog compiler and simulator. It can compile Verilog design and testbench files and run the resulting simulation using `vvp`.

Typical flow:

```text
Verilog RTL + Testbench
          |
          v
      iverilog
          |
          v
    Simulation file
          |
          v
         vvp
          |
          v
   Simulation output
```

### 3.3 Basic commands

Compile a Verilog design and its testbench:

```bash
iverilog -o simulation.out design.v testbench.v
```

Run the simulation:

```bash
vvp simulation.out
```

If the testbench generates a waveform file, it can be opened using a waveform viewer such as GTKWave:

```bash
gtkwave dump.vcd
```

The actual filenames and top-level module may vary depending on the lab collateral.

### 3.4 Running a C program on a RISC-V CPU

The lab connects software execution with a processor implementation.

A typical flow is:

1. Write a C program.
2. Compile it using a RISC-V cross-compiler.
3. Link the required startup code and support files.
4. Convert or load the program into the format expected by the test environment.
5. Run the processor testbench in simulation.
6. Observe the output and check whether it matches the expected result.

A RISC-V instruction-set simulator such as Spike and an RTL simulator such as Icarus Verilog serve different purposes:

| Tool | Purpose |
|---|---|
| RISC-V GCC | Compiles C and assembly for a RISC-V target. |
| `objdump` | Disassembles an executable to inspect instructions. |
| Spike | Simulates RISC-V instruction-set behavior. |
| Icarus Verilog (`iverilog` / `vvp`) | Compiles and simulates Verilog RTL and testbenches. |
| GTKWave | Displays simulation waveforms. |

Do not treat a successful Spike run as proof that a Verilog CPU passes RTL verification. They validate different parts of the system.

---

## 4. Important RISC-V instructions reviewed

| Instruction | Description |
|---|---|
| `lui` | Load upper immediate. |
| `addi` | Add immediate. |
| `mv` | Copy a register value; assembler pseudoinstruction. |
| `ld` | Load a 64-bit doubleword. |
| `sd` | Store a 64-bit doubleword. |
| `lw` | Load a 32-bit word with sign extension on RV64. |
| `auipc` | Add upper immediate to the program counter. |
| `jalr` | Jump and link register. |
| `addw` | 32-bit addition with sign-extended result on RV64. |
| `mulw` | 32-bit multiplication with sign-extended result on RV64. |
| `divw` | Signed 32-bit division with sign-extended result on RV64. |

Some instructions such as `mulw` and `divw` belong to the RV64M extension rather than the base RV64I instruction set. The selected `-march` option must include the required extension when compiling code that uses them.

---

## 5. Key learning outcomes

After this training day, I can explain:

1. The purpose of an ABI and how it differs from an ISA and API.
2. How 64-bit doublewords are arranged in byte-addressable memory.
3. How load, arithmetic, and store instructions operate.
4. The 32 integer registers and their standard ABI names.
5. How arguments and return values are passed during a RISC-V function call.
6. How a C program can call a function written in assembly.
7. The difference between instruction-set simulation and RTL verification.
8. The basic role of Icarus Verilog, `vvp`, and GTKWave in hardware verification.

## 6. Personal learning summary

On Day 2, I studied the RISC-V Application Binary Interface and how software components communicate at the machine level. I learned the purpose of the 32 integer registers and their ABI names, how doubleword data is loaded and stored, and how arithmetic instructions operate on register values.

I also explored function calling between C and RISC-V assembly, including argument passing, return values, and the role of the return-address register. Finally, I learned the basic verification flow using Verilog RTL, testbenches, Icarus Verilog, and simulation output.

**Main takeaway:** The ABI connects compiled software components through agreed register, stack, and calling conventions, while verification checks whether the processor hardware behaves as expected.

---

## 7. Quick revision

- ABI = rules for binary-level software interaction.
- RV64 doubleword = 64 bits = 8 bytes.
- `ld` = load doubleword; `sd` = store doubleword.
- `a0`–`a7` = argument registers.
- `a0` = primary integer return-value register.
- `ra` = return address.
- `sp` = stack pointer.
- `jal` = jump and link.
- `ret` = return from a function.
- Icarus Verilog = Verilog compiler/simulator.
- GTKWave = waveform viewer.
- Spike = RISC-V instruction-set simulator.

---

*Day 2 training notes: ABI and Basic Verification.*
