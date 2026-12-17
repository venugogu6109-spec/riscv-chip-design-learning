# L2 – From Applications to Hardware

## Lesson overview

This lesson explains how a program written by an application developer can ultimately run on a physical processor. It connects the software stack, the RISC-V Instruction Set Architecture (ISA), the processor's RTL implementation, synthesis, and physical design.

The central idea is:

> Applications are written using programming languages. A compiler and assembler translate the program into machine instructions. A processor that implements the relevant ISA executes those instructions. The processor itself is designed in RTL, synthesized into logic, and physically implemented as a chip layout.

---

## Image 1 – Application software, system software, and hardware

![Application software, system software, and hardware](images/01-application-system-software-and-hardware.webp)

### What is shown?

The diagram divides a computer system into three broad layers.

### 1. Application software

Application software is what users interact with to perform tasks. The image gives examples such as a browser, document editor, presentation tool, and spreadsheet.

Other examples include:
- a stopwatch application,
- a web browser,
- a media player,
- an office application,
- an engineering or design tool.

An application expresses the task the user wants the computer to perform. It does not normally control individual processor transistors or directly manage every hardware operation.

### 2. System software

System software provides services between applications and the hardware. Examples include:
- operating systems such as Linux and Windows,
- device drivers,
- system libraries,
- compilers and other development tools.

The diagram highlights three operating-system responsibilities:

- **I/O operations:** providing controlled access to devices such as storage, keyboard, display, and network interfaces.
- **Memory allocation:** managing memory resources and providing processes with memory.
- **Low-level system functions:** handling services such as process scheduling, files, interrupts, and access to hardware.

The exact division of responsibilities depends on the operating system and software environment. A compiler is a development tool, while an operating system manages program execution and system resources.

### 3. Hardware

Hardware is the physical electronic system: processor, memory, buses, peripherals, and other circuits. At the processor level, digital logic interprets and executes machine instructions.

The arrows show that applications depend on system software and that software ultimately relies on hardware. The relationship is not simply a one-way conversion: applications request services, the operating system coordinates resources, and hardware performs the electrical operations.

### Key takeaway

Application software describes *what task should be done*. System software manages and supports execution. Hardware performs the operations physically.

---

## Image 2 – Stopwatch application through the software and hardware stack

![Stopwatch application flow](images/02-stopwatch-application-flow.webp)

### What is shown?

The example uses a stopwatch application to make the software-to-hardware flow easier to understand.

A user sees a timer counting seconds. Behind that simple interface, several layers cooperate:

1. The application is written in a programming language such as C.
2. A compiler translates the C source into instructions for a target processor.
3. An assembler or compiler toolchain produces machine-code instructions.
4. The operating system and runtime environment support program execution where applicable.
5. The processor fetches, decodes, and executes the machine instructions.
6. Hardware interacts with memory and input/output devices as required.

### Stopwatch program logic

A basic stopwatch needs variables to hold hours, minutes, and seconds. Its logic repeatedly:
- updates the seconds value,
- rolls seconds over when they reach 60,
- increments minutes,
- rolls minutes over when they reach 60,
- increments hours,
- updates the displayed time.

A real stopwatch also needs a timing source. Software delays such as `sleep(1)` are illustrative; they do not guarantee an exact one-second interval. Real applications generally use operating-system timers or hardware timer facilities.

### Why does this example matter?

A stopwatch looks like a simple application, but it depends on a chain of software and hardware components. The processor does not understand the visual idea of a stopwatch. It executes basic instructions such as arithmetic, loads, stores, branches, and calls that implement the program's logic.

---

## Image 3 – Stopwatch C source and RISC-V disassembly

![Stopwatch C source and RISC-V disassembly](images/03-stopwatch-c-source-and-riscv-disassembly.webp)

### Left side: C source code

The left panel shows a C program for a stopwatch. It includes standard headers, declares time variables, and uses a loop to update the time.

Important C concepts visible in the example:

- `#include`: makes declarations from header files available.
- `int main()`: the program's entry function in a typical hosted C program.
- variables: hold the current hour, minute, and second values.
- `while(1)`: creates a loop that continues until the program is externally stopped or the loop is otherwise exited.
- `if` statements: handle rollover conditions such as 60 seconds or 60 minutes.
- `printf`: formats text for output.
- `sleep`: requests a delay in environments that provide the relevant function.

### Right side: RISC-V assembly output

The right panel shows disassembled instructions generated for a RISC-V target.

A disassembler displays machine-code instructions in a readable form. It commonly shows:
- instruction addresses,
- machine-code encodings,
- assembly mnemonics,
- operands such as registers and immediate values,
- branch labels or offsets.

Examples of common RISC-V instruction families include:
- arithmetic instructions such as `addi` and `add`,
- load and store instructions such as `lw`, `ld`, `sw`, and `sd` depending on the target,
- conditional branches such as `beq` and `bne`,
- jump and function-call instructions such as `jal` and `jalr`.

The exact instructions depend on whether the target is RV32 or RV64, the compiler, optimization settings, ABI, and libraries.

### Important distinction

C source code is not directly executed by the CPU. The compiler translates it into target-specific instructions. The processor executes the encoded machine instructions defined by its ISA.

---

## Image 4 – Compiler input and assembly output

![C source and assembly output](images/04-c-source-and-assembly-output.webp)

This image isolates the two main artifacts:

### Compiler input

The left panel is the C source code. It expresses the stopwatch algorithm in a human-readable, high-level language.

### Compiler and assembler output

The right panel is the RISC-V assembly listing. It shows how the source program has been represented using the target processor's instruction set.

### What happens between them?

A simplified toolchain flow is:

```text
C source file (.c)
       |
       v
C compiler
       |
       v
Assembly file (.s)
       |
       v
Assembler
       |
       v
Object file (.o)
       |
       v
Linker + required libraries
       |
       v
Executable / firmware image
```

Some compiler drivers perform several of these steps automatically. The output format depends on the target environment. A bare-metal firmware image and a Linux executable may have different startup code, libraries, and runtime requirements.

### Why the assembly listing is useful

Reading assembly helps connect high-level C statements with actual processor operations. It is especially useful when learning:
- register usage,
- arithmetic and logical operations,
- memory access,
- branches and loops,
- function calls and returns,
- calling conventions.

---

## Image 5 – ISA as the interface between software and hardware

![ISA, instruction encoding, RTL, and hardware](images/05-isa-instructions-rtl-and-hardware.webp)

### 1. Instruction Set Architecture (ISA)

The blue box describes the ISA as an abstract interface or architecture of a computer.

The ISA specifies the programmer-visible behaviour of a processor, including:
- available instructions,
- register set,
- data types and operand widths,
- instruction encodings,
- memory and control-flow behaviour,
- privilege and exception behaviour where defined.

The ISA is a contract between software and processor implementations. Software compiled for a particular ISA can run on different processors that correctly implement the required ISA features, subject to platform and ABI compatibility.

### 2. Assembly instruction

The image uses this example:

```asm
add x6, x10, x6
```

Meaning:
- read the value in register `x10`,
- read the value in register `x6`,
- add the two values,
- write the result to register `x6`.

In RISC-V assembly syntax, the destination register is written first. This instruction does not directly access memory; it operates on register values.

### 3. Machine-code encoding

The assembler converts the assembly instruction into a binary instruction encoding. The CPU does not receive the text `add x6, x10, x6`; it receives bits representing the instruction.

The exact bit pattern is determined by the RISC-V instruction format and the register fields. The image's binary example illustrates this translation.

### 4. RTL implementation

The lower part shows Verilog RTL for a processor core. RTL describes the digital logic that implements instruction behaviour.

For an instruction such as `add`, the processor must:
- fetch the instruction,
- decode its opcode and register fields,
- read the source registers,
- select the arithmetic operation,
- write the result to the destination register,
- update the program counter.

### 5. Hardware

The processor hardware implements the RTL behaviour. It contains structures such as registers, arithmetic logic, control logic, and connections to memory and peripherals.

### Key takeaway

The ISA defines *what an instruction means*. RTL defines *how the processor implements it*. Physical hardware realizes that implementation.

---

## Image 6 – Three major stages in a RISC-V chip-design journey

![ISA, RTL and synthesis, and physical design stages](images/06-three-stages-isa-rtl-physical-design.webp)

The diagram separates the learning and implementation journey into three major parts.

### Part 1 – RISC-V Instruction Set Architecture

This stage focuses on the software-visible architecture:
- instruction formats,
- registers,
- arithmetic and logical instructions,
- memory access instructions,
- branches and jumps,
- instruction encoding and assembly.

The goal is to understand the instructions that a RISC-V processor must execute.

### Part 2 – RTL and synthesis of a RISC-V-based core

This stage moves from architecture to hardware implementation.

- RTL is written in a hardware description language such as Verilog.
- Simulation checks the RTL's behaviour using testbenches.
- Synthesis converts RTL into a gate-level netlist using a target cell library.
- The synthesized netlist represents the logic using standard cells such as flip-flops and logic gates.

The image identifies PicoRV32 as an example RISC-V core. PicoRV32 is a compact, configurable RISC-V CPU core written in Verilog.

### Part 3 – Physical design implementation

This stage turns the synthesized netlist into a physical layout.

Typical activities include:
- floorplanning,
- power planning,
- placement of standard cells,
- clock-tree synthesis,
- routing,
- timing and physical checks.

The output is a layout containing cell locations and interconnections. The exact flow and checks depend on the technology and design methodology.

### Netlist versus layout

A **netlist** describes which cells are connected to which other cells. A **layout** describes where those cells and wires are physically placed.

They are related, but they are not the same artifact.

---

## Image 7 – Synthesized netlist and physical-design implementation

![Synthesized netlist and physical layout](images/07-synthesized-netlist-and-physical-layout.webp)

### Synthesized netlist

The upper-right diagram represents a synthesized logic netlist.

A synthesis tool maps RTL behaviour into cells available in a technology library. The netlist may contain:
- combinational logic gates,
- flip-flops,
- buffers,
- arithmetic structures,
- connections between cell pins.

The netlist is a logical connectivity representation. It does not yet show the final physical placement and routing of every cell.

### Physical-design implementation

The lower-right image represents the physical layout. The physical-design tools place cells and route wires while trying to satisfy constraints such as timing, area, and power.

### Simplified flow

```text
Verilog RTL
    |
    v
Logic synthesis
    |
    v
Gate-level netlist
    |
    v
Floorplan and power planning
    |
    v
Placement
    |
    v
Clock-tree synthesis
    |
    v
Routing
    |
    v
Physical verification and timing analysis
    |
    v
Final layout database
```

The exact order and naming of steps can vary between implementation flows.

### What to observe

- The netlist is a logical description of cells and connections.
- The layout is a geometric representation of cells and wires.
- Physical design must preserve the intended logical connectivity while meeting implementation constraints.

---

## Image 8 – Physical-design implementation of the processor

![Physical-design implementation](images/08-physical-design-implementation.webp)

This image reinforces the transition from a synthesized design to a physical hardware layout.

### From netlist to physical layout

After synthesis, the design is represented by standard-cell instances and logical nets. Physical-design tools assign locations to cells and create routing paths to connect them.

### Important physical-design concepts

- **Placement:** deciding where standard cells are located on the chip.
- **Routing:** creating metal-wire connections between cell pins.
- **Clock distribution:** delivering the clock to sequential elements with controlled skew and delay.
- **Timing analysis:** checking whether signals arrive within required timing limits.
- **Physical verification:** checking layout rules and connectivity according to the technology's requirements.

### Why physical design matters

A logically correct netlist is not automatically a usable chip. Cells must fit within the floorplan, wires must be routed, clock signals must be distributed, and timing and physical constraints must be satisfied.

---

## Complete application-to-hardware flow

```text
User / Application
        |
        v
C source code
        |
        v
Compiler
        |
        v
RISC-V assembly
        |
        v
Assembler and linker
        |
        v
Machine-code program
        |
        v
RISC-V ISA contract
        |
        v
RISC-V CPU implementation (Verilog RTL)
        |
        v
RTL simulation and verification
        |
        v
Logic synthesis
        |
        v
Gate-level netlist
        |
        v
Physical design
        |
        v
Chip layout
```

**Important:** The software compilation flow produces a program for a processor. The RTL synthesis and physical-design flow produces the processor hardware. These are distinct flows: the compiled program runs on the hardware implementation.

## Key terms

| Term | Simple explanation |
|---|---|
| Application software | Programs used to perform user tasks |
| System software | Software that manages resources and supports applications |
| Operating system | Manages processes, memory, devices, and system services |
| Compiler | Translates source code into a target representation |
| Assembler | Converts assembly instructions into machine-code encodings |
| Linker | Combines object files and libraries into an executable image |
| ISA | Contract defining instructions and programmer-visible processor behaviour |
| Machine code | Binary encoding of processor instructions |
| RTL | Hardware behaviour described in a language such as Verilog |
| Synthesis | Converts RTL into a mapped logic netlist |
| Netlist | Cells and their logical connections |
| Physical design | Places cells and routes wires to implement the netlist |
| Layout | Geometric representation of the implemented chip |

## Learning outcomes

After this lesson, I should be able to:

1. Differentiate application software, system software, and hardware.
2. Explain the stopwatch example as an application running through a software and hardware stack.
3. Describe how C source code is translated into RISC-V assembly and machine code.
4. Explain the ISA as the interface between software and processor hardware.
5. Explain how Verilog RTL implements the behaviour defined by the ISA.
6. Differentiate RTL, synthesized netlist, and physical layout.
7. Describe the broad stages of synthesis and physical design.

## Personal learning summary

In this lesson, I learned how a high-level application can be connected to the physical processor. I followed the stopwatch example from C source code to RISC-V assembly and machine instructions. I also understood that the ISA defines the instruction behaviour, while Verilog RTL describes the hardware implementation. Finally, I learned how synthesis creates a gate-level netlist and physical design turns that netlist into a placed-and-routed chip layout.

---

## Repository structure

Keep this README and its image folder together:

```text
L2-From-Applications-to-Hardware/
├── README.md
└── images/
    ├── 01-application-system-software-and-hardware.webp
    ├── 02-stopwatch-application-flow.webp
    ├── 03-stopwatch-c-source-and-riscv-disassembly.webp
    ├── 04-c-source-and-assembly-output.webp
    ├── 05-isa-instructions-rtl-and-hardware.webp
    ├── 06-three-stages-isa-rtl-physical-design.webp
    ├── 07-synthesized-netlist-and-physical-layout.webp
    └── 08-physical-design-implementation.webp
```

The image links in this README are relative paths. GitHub will render them when the `images` folder is uploaded alongside `README.md`.
