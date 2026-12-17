# L2 – RISC-V GCC Compile and Disassemble

## Lesson overview

This practical demonstrates how a C program is cross-compiled for a 64-bit RISC-V target and how the generated machine code is inspected using `objdump`.

The main workflow is:

1. Write a simple C program that calculates the sum from 1 to 100.
2. Compile the C source using the RISC-V GNU cross-compiler.
3. Inspect the generated RISC-V ELF file.
4. Disassemble machine-code instructions into readable assembly.
5. Read instruction addresses, opcodes, mnemonics, operands, and branch targets.
6. Use hexadecimal arithmetic to understand address differences and offsets.

> **Important distinction:** Running `gcc` on the host normally creates code for the host CPU. The `riscv64-unknown-elf-gcc` command is a cross-compiler that generates code for a RISC-V target.

---

## Image 1 – Cross-compiling the C program for RV64I

![C source and RISC-V cross compilation](images/01-cross-compile-sum1ton-for-rv64i.webp)

### What the image shows

The C program calculates the sum of integers from 1 through 100:

```c
#include <stdio.h>

int main(void)
{
    int i, sum = 0, n = 100;

    for (i = 1; i <= n; ++i) {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);
    return 0;
}
```

The source is compiled using:

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

The file is then listed:

```bash
ls -ltr sum1ton.o
```

### Meaning of the compiler options

| Option | Meaning |
|---|---|
| `riscv64-unknown-elf-gcc` | GNU C cross-compiler targeting 64-bit RISC-V bare-metal ELF |
| `-O1` | Enable a basic level of compiler optimization |
| `-mabi=lp64` | Use the 64-bit integer, long, and pointer ABI |
| `-march=rv64i` | Generate instructions for the RV64I base integer ISA |
| `-o sum1ton.o` | Name the output file `sum1ton.o` |
| `sum1ton.c` | Input C source file |

The `.o` suffix usually suggests an object file, but the actual file type depends on the compiler options. Since this command does not use `-c`, GCC normally performs the link step as well. The filename extension alone does not determine whether a file is an object file or executable.

### Why cross-compilation is needed

The development computer may use an x86-64 processor, while the target system uses RISC-V. A cross-compiler translates the C program into instructions for the selected RISC-V architecture rather than the host architecture.

---

## Image 2 – Disassembly and interpreting instruction addresses

![RISC-V disassembly and hexadecimal address](images/02-objdump-disassembly-and-address.webp)

### What the image shows

The terminal displays a section of RISC-V disassembly. A disassembly line generally contains:

1. **Address:** where the instruction is located in the program's address space.
2. **Machine-code encoding:** the instruction represented as hexadecimal bits.
3. **Mnemonic:** the human-readable instruction name, such as `lui`, `addi`, `sd`, or `jal`.
4. **Operands:** registers, constants, or memory references used by the instruction.

Example format:

```text
100b0:  00001637    lui  a2,0x1
100b4:  00021537    lui  a0,0x21
100b8:  ff010113    addi sp,sp,-16
```

The calculator is in Programmer mode and shows a hexadecimal address alongside its decimal equivalent. This is useful because disassembly addresses are commonly written in hexadecimal.

### Understanding the visible instructions

- `lui` – load an upper immediate value into a register.
- `addi` – add an immediate constant to a register.
- `sd` – store a doubleword to memory.
- `ld` – load a doubleword from memory.
- `jal` – jump and link; commonly used for function calls.
- `ret` – return from a function (a pseudoinstruction).

The exact register values and effects depend on each instruction's operands.

---

## Image 3 – Starting the RISC-V objdump command

![Starting objdump disassembly command](images/03-starting-objdump-command.webp)

### What the image shows

The terminal shows the beginning of the command:

```bash
riscv64-unknown-elf-objdump -d
```

To disassemble the generated file, provide its filename:

```bash
riscv64-unknown-elf-objdump -d sum1ton.o
```

### What is objdump?

`objdump` is a binary inspection utility supplied with the GNU toolchain. It can display information stored in object files and executable files.

Useful options:

| Option | Purpose |
|---|---|
| `-d` | Disassemble executable sections |
| `-D` | Disassemble all sections, not only those expected to contain code |
| `-h` | Display section headers |
| `-f` | Display file header information |
| `-S` | Mix source code with disassembly when source information is available |

Useful commands:

```bash
riscv64-unknown-elf-objdump -d sum1ton.o
riscv64-unknown-elf-objdump -h sum1ton.o
riscv64-unknown-elf-objdump -f sum1ton.o
```

---

## Image 4 – Reading disassembly beyond main()

![Disassembly of runtime helper routines](images/04-disassembly-runtime-routines.webp)

### What the image shows

The terminal displays disassembled routines with labels such as:

- `__clzdi2`
- `__clz_tab`

These are examples of compiler runtime/library helper routines. They are not necessarily functions written directly in the user's C source code.

### Why do these routines appear?

A compiler may generate calls to helper routines when an operation is not implemented directly by a single instruction or when runtime support is required. The final linked program can therefore contain code beyond the `main()` function.

### Understanding the displayed instructions

- `mv` – pseudoinstruction that copies a register value.
- `jr` – jump to an address held in a register.
- `neg` – negate a value.
- `slli` – shift a value left logically.
- `bnez` – branch if a register is not zero.
- `ret` – return to the caller.

### Learning point

Do not assume every disassembled instruction belongs to `main()`. Use function labels and symbol names to identify which routine is being inspected.

---

## Image 5 – Inspecting the main function and its instructions

![Main function disassembly with hexadecimal calculator](images/05-main-function-instruction-analysis.webp)

### What the image shows

The terminal shows assembly instructions around the `main` function and nearby program sections. The calculator is used to perform hexadecimal arithmetic.

Some common instructions visible in the disassembly include:

- `addi` – add an immediate value.
- `sd` – store a doubleword.
- `li` – load an immediate value (pseudoinstruction).
- `lui` – load an upper immediate.
- `bnez` / `beqz` – conditional branch pseudoinstructions.
- `jal` – jump and link.
- `ret` – return.

### How a loop appears in assembly

The C loop:

```c
for (i = 1; i <= n; ++i) {
    sum += i;
}
```

must be translated into operations that initialize values, compare or branch based on a condition, update the sum, increment the loop variable, and repeat.

The compiler may choose different instruction sequences depending on optimization level and target ISA. Therefore, do not expect the assembly to look exactly like the C source.

### Why inspect main()?

The `main` label provides a useful starting point for connecting source-level logic with the generated RISC-V instructions.

---

## Image 6 – Hexadecimal arithmetic in Programmer mode

![Hexadecimal calculation in programmer calculator](images/06-hexadecimal-address-calculation.webp)

### What the image shows

The Programmer calculator displays a hexadecimal calculation and its equivalent decimal value. This demonstrates how to switch between number bases when interpreting addresses and instruction encodings.

For example, the screenshot shows a hexadecimal value `C` and its decimal equivalent `12`.

\[
( C )_{16} = ( 12 )_{10}
\]

Hexadecimal uses sixteen symbols:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

The letters represent decimal values 10 through 15.

### Why hexadecimal is used in computer architecture

A hexadecimal digit represents exactly four binary bits. It is therefore a compact way to read machine-code encodings, memory addresses, and register values.

---

## Image 7 – Calculating the difference between two addresses

![Hexadecimal address offset calculation](images/07-address-offset-calculation.webp)

### What the image shows

The Programmer calculator shows the hexadecimal subtraction:

```text
0x100E0 - 0x100B0 = 0x30
```

The result is:

\[
(30)_{16} = (48)_{10}
\]

This is an example of calculating the distance between two addresses.

### Why address differences matter

Instruction addresses help us locate code in memory. When comparing two addresses, subtracting the smaller address from the larger gives the byte distance between them.

For example:

```text
Address A = 0x100B0
Address B = 0x100E0
Difference = 0x30 bytes = 48 bytes
```

For ordinary 32-bit RISC-V instructions, each instruction occupies 4 bytes. However, when compressed instructions are enabled, 16-bit instructions can also occur. The shown build targets `rv64i` without the compressed extension, so its base instructions are 4 bytes each.

---

## Complete practical workflow

### 1. Compile the C program

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.elf sum1ton.c
```

### 2. Check the generated file

```bash
ls -l sum1ton.elf
```

### 3. Inspect the file type and architecture

```bash
riscv64-unknown-elf-objdump -f sum1ton.elf
```

### 4. Disassemble the program

```bash
riscv64-unknown-elf-objdump -d sum1ton.elf
```

### 5. Display source alongside assembly, if debug information is available

```bash
riscv64-unknown-elf-gcc -g -O1 -mabi=lp64 -march=rv64i -o sum1ton.elf sum1ton.c
riscv64-unknown-elf-objdump -S -d sum1ton.elf
```

> The generated RISC-V executable is not normally runnable directly on an x86-64 Linux host. To execute it, use a compatible RISC-V simulator or target board. This lesson focuses on compilation and disassembly.

## Key concepts learned

| Concept | What it means |
|---|---|
| Cross-compilation | Generating code for a target architecture different from the host |
| ISA | The instruction set supported by the processor |
| `-march=rv64i` | Selects the RV64I base integer instruction set |
| ABI | Defines conventions for calling functions and using data types |
| ELF | Executable and Linkable Format used for program files |
| Disassembly | Converting machine-code bytes into readable assembly |
| Mnemonic | Human-readable name of an instruction |
| Opcode encoding | Binary/hex representation of an instruction |
| Symbol | A named function or object in a binary |
| Address offset | Difference between two memory addresses |

## Learning outcomes

After this practical, I should be able to:

1. Explain why a RISC-V cross-compiler is used.
2. Compile a C source file for the RV64I architecture.
3. Understand the purpose of `-O1`, `-mabi`, and `-march`.
4. Use `objdump` to disassemble a RISC-V ELF file.
5. Identify instruction addresses, machine-code encodings, mnemonics, and operands.
6. Recognize common RISC-V instructions and pseudoinstructions.
7. Understand why runtime helper routines can appear in disassembly.
8. Convert hexadecimal values to decimal and calculate address offsets.

## Personal learning summary

In this practical, I connected a C program with the RISC-V machine instructions generated by a cross-compiler. I learned how target architecture and ABI options affect compilation, how to inspect the resulting ELF file, and how to use `objdump` to read assembly instructions. I also practiced hexadecimal arithmetic to understand instruction addresses and memory offsets.

---

## Repository structure

Keep the README and image directory together:

```text
L2-RISC-V-GCC-Compile-and-Disassemble/
├── README.md
└── images/
    ├── 01-cross-compile-sum1ton-for-rv64i.webp
    ├── 02-objdump-disassembly-and-address.webp
    ├── 03-starting-objdump-command.webp
    ├── 04-disassembly-runtime-routines.webp
    ├── 05-main-function-instruction-analysis.webp
    ├── 06-hexadecimal-address-calculation.webp
    └── 07-address-offset-calculation.webp
```

The README uses relative image paths. Upload the `images` directory alongside `README.md` so GitHub can render all seven images.
