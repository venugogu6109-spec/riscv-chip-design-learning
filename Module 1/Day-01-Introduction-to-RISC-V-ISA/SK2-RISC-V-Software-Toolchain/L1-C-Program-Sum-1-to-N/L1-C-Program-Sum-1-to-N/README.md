# L1 – C Program: Sum of 1 to N

## Lesson overview

This practical lesson demonstrates how to create, compile, and execute a simple C program in a Linux environment. The program calculates the sum of all integers from 1 to a user-provided number `N`.

The practical workflow is:

1. Explore the Linux home directory and locate the working files.
2. Create or edit the C source file.
3. Compile the program using GCC.
4. Run the generated executable.
5. Test the program with different values of `N` and verify the output.

---

## Image 1 – Linux home directory and RISC-V tool directories

![Linux home directory and development folders](images/01-linux-home-directory-and-riscv-tools.webp)

### What the image shows

The terminal displays the contents of the user's Linux home directory. The `ls -l` style listing shows files and folders, their permissions, ownership, size, and modification time.

Some visible directories are related to RISC-V development, such as:

- `riscv_toolchain`
- `riscv_examples`
- `riscv-gnu-toolchain-rv32i`
- `riscv-gnu-toolchain-rv32im`
- `riscv_workshop_collaterals`
- `picorv32`

The listing also shows a C source file named `sum1ton.c` and an executable named `a.out`.

### Understanding the listing

A long directory listing commonly contains:

- **Permissions:** for example, `drwxr-xr-x` indicates a directory and its access permissions.
- **Owner and group:** the account and group that own the file.
- **Size:** file size in bytes.
- **Date/time:** last modification time.
- **Name:** file or directory name.

Useful Linux commands:

```bash
pwd       # display the current working directory
ls        # list files and directories
ls -l     # show a detailed listing
cd        # return to the home directory
```

### Learning point

Before compiling a program, confirm that the terminal is in the correct directory and that the source file is present.

---

## Image 2 – Editing and compiling the C program with GCC

![Editing and compiling sum1ton.c](images/02-editing-and-compiling-c-program.webp)

### What the image shows

The terminal demonstrates opening the C source file in the Leafpad text editor and compiling it using GCC.

```bash
leafpad sum1ton.c &
gcc sum1ton.c
```

- `leafpad sum1ton.c &` opens the source file in the Leafpad editor. The `&` runs the editor in the background so the terminal can still be used.
- `gcc sum1ton.c` compiles the C source code.
- If no output filename is specified, GCC normally creates an executable named `a.out` in the current directory.

The screenshot also shows a GTK warning about a module. That warning is related to the desktop application's GTK environment, not necessarily a C compilation error. The important check is whether GCC reports errors and whether the executable is created.

### Example C program

```c
#include <stdio.h>

int main(void)
{
    int n, i;
    int sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### How the program works

1. `#include <stdio.h>` provides standard input/output functions such as `printf()` and `scanf()`.
2. `int main(void)` is the program's entry point.
3. `sum = 0` initializes the accumulator.
4. `scanf("%d", &n)` reads the input integer.
5. The `for` loop starts at 1 and continues until `i` reaches `n`.
6. Each loop iteration adds `i` to `sum`.
7. `printf()` displays the final result.
8. `return 0` indicates successful program completion.

### Compile and run

```bash
gcc sum1ton.c
./a.out
```

A clearer alternative is to choose the executable name:

```bash
gcc sum1ton.c -o sum1ton
./sum1ton
```

---

## Image 3 – Program execution: sum from 1 to 15

![Sum program output for 15](images/03-running-sum-program-output-15.webp)

### What the image shows

The terminal runs the compiled program and displays:

```text
Sum of numbers from 1 to 15 is 15
```

The screenshot appears to show an earlier test output of `15`; for the stated task of summing every integer from 1 through 15, the mathematically correct result is **120**.

### Manual calculation

\[
1+2+3+\cdots+15 = 120
\]

The arithmetic-series formula is:

\[
S = \frac{N(N+1)}{2}
\]

For \(N=15\):

\[
S = \frac{15 \times 16}{2} = 120
\]

### Important debugging lesson

If the program prints `15` instead of `120`, check the C source code. A common mistake is assigning `sum = i` instead of accumulating with `sum = sum + i`, or printing the wrong variable.

Correct accumulation:

```c
sum = sum + i;
```

The expected output for input `15` is:

```text
Enter a number: 15
Sum of numbers from 1 to 15 is 120
```

---

## Image 4 – Program execution: sum from 1 to 100

![Sum program output for 100](images/04-running-sum-program-output-5050.webp)

### What the image shows

The terminal shows the program being executed with the value `100`. The displayed result is:

```text
Sum of numbers from 1 to 100 is 5050
```

This is the correct result.

### Verify using the formula

\[
S = \frac{N(N+1)}{2}
\]

For \(N=100\):

\[
S = \frac{100 \times 101}{2}
\]

\[
S = 5050
\]

This test verifies that the loop adds all values from 1 through 100.

### Why test multiple inputs?

Testing different values helps identify errors such as:

- incorrect loop conditions,
- starting the loop at 0 or 2 instead of 1,
- stopping before reaching `N`,
- overwriting the sum instead of accumulating it,
- using the wrong variable in the output.

---

## Understanding the algorithm

```text
Start
  |
  v
Read N
  |
  v
sum = 0, i = 1
  |
  v
Is i <= N?
  | Yes
  v
sum = sum + i
  |
  v
i = i + 1
  |
  +------> Check condition again
  |
  No
  v
Print sum
  |
  v
Stop
```

## Time and space complexity

For the loop-based implementation:

- **Time complexity:** \(O(N)\), because the loop runs N times.
- **Auxiliary space complexity:** \(O(1)\), because only a fixed number of variables are used.

The same sum can also be calculated using the formula \(N(N+1)/2\), which takes constant time with suitable integer types and overflow checks.

## Practical commands learned

| Command | Purpose |
|---|---|
| `pwd` | Show the current directory |
| `ls -l` | List files with details |
| `cd` | Change directory |
| `leafpad sum1ton.c &` | Open the C file in the editor |
| `gcc sum1ton.c` | Compile the C program |
| `./a.out` | Run the default GCC executable |
| `gcc sum1ton.c -o sum1ton` | Compile with a chosen executable name |
| `./sum1ton` | Run the named executable |

## Learning outcomes

After this practical, I should be able to:

1. Navigate Linux directories using terminal commands.
2. Identify source files and executable files.
3. Create and edit a C program in a Linux environment.
4. Compile C source code using GCC.
5. Execute a compiled program from the terminal.
6. Explain how a `for` loop calculates the sum from 1 to N.
7. Verify program output using the arithmetic-series formula.

## Personal learning summary

In this practical, I worked through the basic C development cycle in Linux: locating files, editing a C source file, compiling it with GCC, and executing the generated program. I learned how a loop accumulates values from 1 to N and how to validate the result with the arithmetic-series formula. Testing multiple inputs is important because successful compilation alone does not guarantee that the program's logic is correct.

---

## Repository structure

Keep this README and the images folder together:

```text
L1-C-Program-Sum-1-to-N/
├── README.md
└── images/
    ├── 01-linux-home-directory-and-riscv-tools.webp
    ├── 02-editing-and-compiling-c-program.webp
    ├── 03-running-sum-program-output-15.webp
    └── 04-running-sum-program-output-5050.webp
```

The README uses relative image paths. GitHub displays the images when the `images` folder is uploaded alongside this README.
