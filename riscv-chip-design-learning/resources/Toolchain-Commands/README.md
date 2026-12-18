# RISC-V Toolchain Commands

Common commands used during the workshop. Exact executable prefixes can differ between toolchain installations.

## Check tool availability

```bash
riscv64-unknown-elf-gcc --version
riscv64-unknown-elf-objdump --version
spike --help
```

## Compile C and assembly source

```bash
riscv64-unknown-elf-gcc -O0 -march=rv64i -mabi=lp64 -o program.elf program.c function.S
```

- `-O0`: disables most compiler optimizations, making generated code easier to study.
- `-march=rv64i`: selects the RV64I base integer instruction set.
- `-mabi=lp64`: selects the 64-bit integer/pointer ABI with the LP64 data model.
- `-o`: names the output executable.

## Disassemble an ELF file

```bash
riscv64-unknown-elf-objdump -d program.elf
```

## Run with Spike and the proxy kernel

```bash
spike pk program.elf
```

The `pk` command requires the RISC-V proxy kernel to be installed and available to Spike.

## Inspect ELF metadata

```bash
riscv64-unknown-elf-readelf -h program.elf
riscv64-unknown-elf-nm program.elf
```

## Useful Linux commands

```bash
pwd                 # show current directory
ls -l               # list files
cat source.c        # display a file
less output.txt     # view long output page by page
chmod +x run.sh     # make a script executable
./run.sh            # run a script in the current directory
```

Always check the target architecture, ABI, linker setup, and simulator configuration used by your particular lab before running a command.
