# L3 – Signed and Unsigned Numbers Lab

## Lab objective

In this lab, we explore the maximum and minimum values that can be represented by signed and unsigned integer data types. We compile C programs for the **RISC-V 64-bit (RV64)** target and execute the generated program using **Spike**, a RISC-V ISA simulator.

By the end of this exercise, you should understand:

- The difference between signed and unsigned integer types.
- How integer width determines the representable range.
- The purpose of C format specifiers such as `%u`, `%d`, `%llu`, and `%lld`.
- How to compile a C program using the RISC-V GCC cross-compiler.
- How to run the RISC-V executable using Spike.
- Why correct constants and data types matter when calculating integer limits.

---

## 1. Data types, memory size, and format specifiers

![Data types, memory sizes and format specifiers from the class slide](images/01-data-types-and-format-specifiers.webp)

The class slide introduces four C integer types:

| C data type | Size shown in the slide | `printf` format |
|---|---:|---|
| `unsigned int` | 4 bytes | `%u` |
| `int` | 4 bytes | `%d` |
| `unsigned long long int` | 8 bytes | `%llu` |
| `long long int` | 8 bytes | `%lld` |

One byte contains 8 bits. Therefore:

- 4 bytes = 32 bits.
- 8 bytes = 64 bits.

**Platform note:** These sizes are the sizes shown for the RV64 LP64 environment used in the training. C type sizes can differ across platforms and ABIs. Use `sizeof(type)` to check the actual size on a target.

### Why do format specifiers matter?

`printf()` needs a format specifier that matches the type of the value being printed.

```c
unsigned int u = 100;
int s = -100;
unsigned long long int big_u = 100ULL;
long long int big_s = -100LL;

printf("%u\n", u);
printf("%d\n", s);
printf("%llu\n", big_u);
printf("%lld\n", big_s);
```

Using the wrong format specifier for a value passed to a variadic function such as `printf()` can produce incorrect or undefined behavior.

## 2. Two's-complement reminder

![64-bit two's-complement representation of negative two](images/02-two-complement-negative-two.webp)

Signed integers use two's-complement representation in the RISC-V environment.

To represent a negative number:

1. Write the positive value in the required bit width.
2. Invert all bits.
3. Add 1.

For a 64-bit value:

```text
+2 = 00000000 00000000 ... 00000010
-2 = 11111111 11111111 ... 11111110
```

The most significant bit (MSB) is the sign bit in the two's-complement interpretation:

- MSB `0`: non-negative.
- MSB `1`: negative.

The same 64-bit pattern can be interpreted differently depending on whether the program treats it as signed or unsigned.

## 3. Integer ranges

For an unsigned integer with \(n\) bits:

\[
0 \leq x \leq 2^n-1
\]

For a signed two's-complement integer with \(n\) bits:

\[
-2^{n-1} \leq x \leq 2^{n-1}-1
\]

### 32-bit and 64-bit ranges

| Type | Bits | Minimum | Maximum |
|---|---:|---:|---:|
| `unsigned int` | 32 | 0 | 4,294,967,295 |
| `int` | 32 | -2,147,483,648 | 2,147,483,647 |
| `unsigned long long` | 64 | 0 | 18,446,744,073,709,551,615 |
| `long long` | 64 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |

Notice that unsigned 64-bit integers can represent a larger positive maximum than signed 64-bit integers, because unsigned integers do not reserve a sign bit.

## 4. Lab: find the highest unsigned value

![Spike output showing unsigned long long maximum and test values](images/03-unsigned-long-long-maximum-tests.webp)

The terminal screenshot shows a RISC-V program compiled and run with commands similar to:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i \
    -o unsignedHighest.o unsignedHighest.c

spike pk unsignedHighest.o
```

The output includes:

```text
highest number represented by unsigned long long int is 18446744073709551615
```

This value is:

\[
2^{64}-1 = 18,446,744,073,709,551,615
\]

The screenshot also shows test values such as `1023`, `0`, and `-1024` being used during the exercise. An unsigned type cannot represent a negative mathematical value. If a negative value is converted to an unsigned 64-bit type, it wraps modulo \(2^{64}\). For example:

\[
-1 \pmod {2^{64}} = 2^{64}-1
\]

This is an important distinction between a negative signed value and an unsigned value with the same bit pattern.

## 5. Observe unsigned boundary tests

![Unsigned test results in the terminal](images/04-signed-and-unsigned-boundary-tests.webp)

The screenshots show the program being edited, recompiled, and executed repeatedly to test different values.

The important observations are:

- The maximum `unsigned long long` value is `18446744073709551615`.
- A value such as `1023` is represented normally.
- Zero is the minimum unsigned value.
- A negative number cannot be represented as a negative value by an unsigned type; conversion follows unsigned modulo arithmetic.

When testing boundary values, make sure the variable declaration, constant type, and `printf()` format specifier all agree.

## 6. Lab: find the highest and lowest signed values

![Signed long long terminal output](images/05-signed-long-long-boundary-output.webp)

The lab also attempts to calculate the highest and lowest values for a signed `long long int`.

For a 64-bit signed two's-complement integer:

\[
\text{MAX}=2^{63}-1
\]

\[
\text{MIN}=-2^{63}
\]

Expected values:

```text
highest:  9223372036854775807
lowest:  -9223372036854775808
```

**Important observation from the screenshot:** the displayed output is `2147483647` and `-2147483648`, which are the 32-bit `int` limits, not the 64-bit `long long` limits. The code shown in the editor uses an `(int)` cast around the `pow()` result. That cast narrows the result to 32 bits and is not suitable for calculating 64-bit limits.

This is a useful debugging lesson: assigning a value to a 64-bit variable does not recover bits that were already lost by converting the expression to a 32-bit `int`.

## 7. The code shown in class and its issue

![C code calculating signed limits](images/06-c-code-boundary-calculation.webp)

The screenshot shows code with the following pattern:

```c
long long int max = (int)(pow(2, 63) - 1);
long long int min = (int)(pow(2, 63) * -1);
```

The problem is the cast to `(int)`. It forces the expression into a 32-bit signed integer before assigning it to `long long int`.

There is another concern: `pow()` returns a floating-point value (`double`). Floating-point arithmetic is not the best way to construct exact integer boundary constants.

### Safer and correct C program

Use the standard integer limit macros from `<stdint.h>` and `<inttypes.h>`:

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void) {
    printf("Maximum signed 64-bit value: %" PRId64 "\n", INT64_MAX);
    printf("Minimum signed 64-bit value: %" PRId64 "\n", INT64_MIN);

    printf("Maximum unsigned 64-bit value: %" PRIu64 "\n", UINT64_MAX);
    printf("Minimum unsigned 64-bit value: 0\n");

    return 0;
}
```

For `long long` specifically, the limits are also available through `<limits.h>` as `LLONG_MAX` and `LLONG_MIN`, and can be printed using `%lld`.

## 8. Unsigned maximum output

![Unsigned maximum output in Spike](images/07-unsigned-maximum-output.webp)

The screenshot confirms the unsigned 64-bit maximum:

```text
highest number represented by unsigned long long int is 18446744073709551615
```

This is the largest value possible when all 64 bits are `1`:

```text
11111111 11111111 11111111 11111111
11111111 11111111 11111111 11111111
```

In binary, this is \(2^{64}-1\).

## 9. RISC-V compile and simulation workflow

![RISC-V GCC and Spike terminal workflow](images/08-lab-terminal-results.webp)

The training workflow is:

1. Write the C source file.
2. Compile it using the RISC-V cross-compiler.
3. Produce a RISC-V executable.
4. Run the executable using Spike and the proxy kernel (`pk`).
5. Observe the output and compare it with the expected integer limits.

Example:

```bash
riscv64-unknown-elf-gcc -O0 -mabi=lp64 -march=rv64i \
    -o signedHighest.o signedHighest.c

spike pk signedHighest.o
```

The compiler options in the class screenshots include:

- `riscv64-unknown-elf-gcc`: RISC-V bare-metal cross-compiler.
- `-march=rv64i`: target the RV64I base integer instruction set.
- `-mabi=lp64`: use the LP64 ABI.
- `-O0` or `-Ofast`: optimization setting.
- `-o filename`: choose the output executable name.
- `spike pk program`: run the program in Spike using the proxy kernel.

The exact ABI and ISA options must be compatible with the installed toolchain and simulator environment.

## 10. Key learning outcomes

- Integer data types have a fixed width in a given target environment.
- Unsigned 64-bit values range from 0 through \(2^{64}-1\).
- Signed 64-bit two's-complement values range from \(-2^{63}\) through \(2^{63}-1\).
- Format specifiers must match the C data type.
- A cast to `int` can truncate a wider calculation.
- `pow()` is floating-point; use integer limit macros for exact integer boundaries.
- RISC-V GCC generates target-specific machine code, and Spike can simulate its execution.

## 11. Self-check questions

1. How many bits are present in 8 bytes?
2. What is the difference between `%llu` and `%lld`?
3. What is the maximum unsigned 64-bit integer?
4. What is the minimum signed 64-bit integer?
5. Why did the class code print 32-bit limits even though the variables were `long long int`?
6. Why are `INT64_MAX` and `INT64_MIN` safer than using `pow()` for exact limits?
7. What do `-march=rv64i` and `-mabi=lp64` specify?
8. What is the purpose of running the executable with `spike pk`?

---

*Training note: This README is based on the supplied L3 class screenshots. It records the demonstrated data types, compiler commands, Spike outputs, and boundary-value exercise, and explains the integer-cast issue visible in the signed-limit code.*
