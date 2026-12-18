# L1 – Sum of 1 to N Using RISC-V Assembly

## 1. Lab objective

This lab demonstrates how a C program calls a RISC-V Assembly function, how arguments and return values are passed through registers, and how a loop is implemented using RISC-V instructions.

Learning goals:
- Understand the C-to-Assembly function-call flow.
- Use the RISC-V Application Binary Interface (ABI).
- Pass an input through `a0` and return the result through `a0`.
- Implement addition, increment, comparison, and branching in Assembly.

## 2. C program and Assembly function interface

![C program and Assembly function interface](images/c-to-assembly-function-call.webp)

The C program passes input arguments to the Assembly function using the RISC-V argument registers. The Assembly function performs the calculation and places its return value in `a0`.

### Important ABI registers

| Register | ABI name | Purpose |
|---|---|---|
| `x0` | `zero` | Always contains zero |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x5–x7` | `t0–t2` | Temporary registers |
| `x8` | `s0/fp` | Saved register / frame pointer |
| `x10` | `a0` | First argument and return value |
| `x11` | `a1` | Second argument |
| `x12–x17` | `a2–a7` | Additional argument registers |

**Key point:** Under the standard RISC-V calling convention, the first integer argument is passed in `a0`, the second in `a1`, and an integer return value is placed in `a0`.

## 3. Algorithm and flowchart

![Sum loop flowchart](images/sum-loop-flowchart.webp)

The flowchart shows the basic running-sum process:
1. Start the function.
2. Initialize the sum register.
3. Initialize the counter and store the limit `N`.
4. Add the counter to the running sum.
5. Increment the counter.
6. Check the loop condition.
7. Repeat while the condition is true.
8. Move the result to `a0` and return.

**Important observation:** The displayed flowchart initializes the counter to `0` and repeats while the counter is less than `N`. For `N = 10`, that exact sequence calculates `0 + 1 + ... + 9 = 45`. To calculate the usual sum from `1` through `N`, start the counter at `1` and include `N`. The implementation below uses the corrected logic.

## 4. RISC-V Assembly implementation

The function accepts `N` in `a0` and returns `1 + 2 + ... + N` in `a0`.

```asm
    .text
    .globl sum_to_n

sum_to_n:
    li   t0, 0          # t0 = sum = 0
    li   t1, 1          # t1 = counter = 1

loop:
    blt  a0, t1, done   # if N < counter, finish
    add  t0, t0, t1     # sum = sum + counter
    addi t1, t1, 1      # counter = counter + 1
    j    loop           # repeat

done:
    mv   a0, t0         # return value in a0
    ret                 # return to caller
```

### Instruction explanation

| Instruction | Meaning |
|---|---|
| `li t0, 0` | Initialize sum to zero |
| `li t1, 1` | Initialize counter to one |
| `blt a0, t1, done` | Finish when counter is greater than `N` |
| `add t0, t0, t1` | Add counter to the running sum |
| `addi t1, t1, 1` | Increment counter |
| `j loop` | Jump back to the loop |
| `mv a0, t0` | Place result in return register |
| `ret` | Return to the caller |

`t0` and `t1` are caller-saved temporary registers, so this function does not need to preserve them for the caller.

## 5. C program to call the Assembly function

```c
#include <stdio.h>

extern long sum_to_n(long n);

int main(void)
{
    long n = 10;
    long result = sum_to_n(n);

    printf("Sum from 1 to %ld = %ld\\n", n, result);
    return 0;
}
```

The `extern` declaration tells the C compiler that `sum_to_n` is implemented in another source file, here the Assembly file.

## 6. Dry run for N = 10

| Iteration | Counter | Running sum |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |
| 5 | 5 | 15 |
| 6 | 6 | 21 |
| 7 | 7 | 28 |
| 8 | 8 | 36 |
| 9 | 9 | 45 |
| 10 | 10 | 55 |

**Expected output**

```text
Sum from 1 to 10 = 55
```

## 7. Key learning outcomes

- Understood how a C program passes arguments to an Assembly function.
- Learned the role of RISC-V ABI argument and return registers.
- Used `a0` for the input and return value.
- Implemented a loop using arithmetic and branch instructions.
- Understood how branch conditions control loop execution.
- Learned why correct loop initialization and boundary conditions matter.

## 8. Conclusion

This lab connects a high-level C program with a low-level RISC-V Assembly function. It demonstrates ABI register usage, arithmetic instructions, loop control, and function return behavior. The corrected implementation calculates the sum from `1` to `N`; for `N = 10`, the result is `55`.

**Training topic:** RISC-V ISA – C program to Assembly language  
**Lab:** L1 – Sum of 1 to N Using Assembly
