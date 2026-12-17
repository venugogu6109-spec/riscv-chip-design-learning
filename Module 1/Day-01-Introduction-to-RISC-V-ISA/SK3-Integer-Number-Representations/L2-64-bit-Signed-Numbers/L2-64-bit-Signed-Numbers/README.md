# L2 – 64-bit Signed Numbers

## Learning objectives

After this lesson, you should be able to:

- Explain why signed integers are needed.
- Describe two's-complement representation.
- Find the two's complement of a binary number using invert-and-add-one.
- Identify the most significant bit (MSB) as the sign bit in a fixed-width two's-complement value.
- Explain the signed range of a 64-bit integer.
- Recognize how signed values are represented in RISC-V RV64 registers.
- Compile and run a simple C program that calculates a sum.

---

## 1. Why do we need signed numbers?

![Introduction to two's-complement representation](images/01-two-complement-introduction.webp)

Unsigned integers represent only zero and positive values. But programs also need to represent negative values, such as:

- A temperature below zero.
- A bank balance adjustment.
- A position or movement in the negative direction.
- The result of subtracting a larger number from a smaller number.

A computer stores a fixed number of bits. To represent both positive and negative integers, a standard method called **two's complement** is used.

For a 64-bit value, the same 64 bits can be interpreted as either an unsigned integer or a signed two's-complement integer. The interpretation depends on the instruction or data type being used.

## 2. Two's complement: invert and add one

![Invert the bits and add one](images/02-negative-number-invert-and-add-one.webp)

To form the negative of a positive binary number in a fixed width:

1. Write the positive number using the required number of bits.
2. Invert every bit: change each `0` to `1` and each `1` to `0`. This is called the **one's complement**.
3. Add binary `1`. The result is the **two's complement** representation of the negative number.

### Simple 8-bit example: represent -5

Positive five:

```text
00000101
```

Invert every bit:

```text
11111010
```

Add one:

```text
  11111010
+ 00000001
----------
  11111011
```

Therefore, `11111011` is the 8-bit two's-complement representation of -5.

**Important:** The bit width must stay fixed. Here we used 8 bits. For RV64, use 64 bits.

## 3. The sign bit: MSB

![Positive and negative values identified by the MSB](images/03-sign-bit-and-positive-negative-patterns.webp)

In a two's-complement signed integer:

- MSB `0` indicates a non-negative value.
- MSB `1` indicates a negative value.

For a 64-bit value, the MSB is bit 63. The LSB is bit 0.

Examples:

```text
+2 = 00000000 ... 00000010
-2 = 11111111 ... 11111110
```

The sign bit is a useful quick indicator, but it is not a separate sign-and-magnitude field. All bits together form the two's-complement value.

## 4. Understanding signed place values

![Signed binary place-value interpretation](images/04-signed-value-place-weighting.webp)

For an unsigned 64-bit number, every bit position has a positive weight. In two's complement, the most significant bit has a **negative** weight.

The value is calculated as:

\[
N = -b_{63}2^{63} + \sum_{i=0}^{62} b_i2^i
\]

Each bit \(b_i\) is either 0 or 1.

For example, the 8-bit pattern `11111110` has value:

\[
-128 + 64 + 32 + 16 + 8 + 4 + 2 + 0 = -2
\]

This explains why a pattern beginning with `1` represents a negative number in signed two's-complement interpretation.

## 5. Example: +2 and -2 in 64 bits

![64-bit representations of positive two and negative two](images/05-positive-two-and-negative-two.webp)

The 64-bit representation of +2 is:

```text
00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000010
```

To get -2, invert all 64 bits and add one:

```text
+2:       00000000 ... 00000010
Invert:   11111111 ... 11111101
Add 1:    11111111 ... 11111110
```

So:

```text
-2:       11111111 11111111 11111111 11111111
          11111111 11111111 11111111 11111110
```

A useful property of two's complement is that addition hardware can add positive and negative values using the same binary adder circuitry.

## 6. Signed 64-bit range

A 64-bit two's-complement signed integer has:

\[
2^{64}
\]

possible bit patterns. Half represent negative values and half represent non-negative values.

The range is:

\[
-2^{63} \leq N \leq 2^{63}-1
\]

That is:

| Limit | Decimal value |
|---|---:|
| Minimum signed 64-bit | -9,223,372,036,854,775,808 |
| Maximum signed 64-bit | 9,223,372,036,854,775,807 |

The negative range has one extra value because zero is included among the non-negative values.

In C, the corresponding exact-width type is `int64_t`, declared in `<stdint.h>`. Its limits are available as `INT64_MIN` and `INT64_MAX`.

## 7. Practical C programming: sum from 1 to N

![Terminal output for sum from 1 to 100](images/06-c-program-sum-1-to-100.webp)

The class screenshots show a C program that calculates the sum of integers from 1 to a chosen limit using a loop.

The mathematical formula is:

\[
1+2+\cdots+N = \frac{N(N+1)}{2}
\]

For \(N=100\):

\[
\frac{100 \times 101}{2}=5050
\]

The terminal screenshot shows the program output:

```text
Sum of numbers from 1 to 100 is 5050
```

## 8. Try different values of N

![Terminal output for sum from 1 to 20](images/07-c-program-sum-1-to-20.webp)

For \(N=20\):

\[
\frac{20 \times 21}{2}=210
\]

Expected output:

```text
Sum of numbers from 1 to 20 is 210
```

![Terminal output for sum from 1 to 5](images/08-c-program-sum-1-to-5.webp)

For \(N=5\):

\[
1+2+3+4+5=15
\]

Expected output:

```text
Sum of numbers from 1 to 5 is 15
```

These tests demonstrate that the program changes its result according to the value assigned to `n`.

## 9. C source code used in the exercise

![C source code in the editor](images/09-c-program-source-code.webp)

A clean version of the loop-based program is:

```c
#include <stdio.h>

int main(void) {
    int i;
    int sum = 0;
    int n = 100;

    for (i = 1; i <= n; i++) {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### Explanation

- `#include <stdio.h>` provides the `printf()` function.
- `int main(void)` is the program's entry point.
- `sum = 0` initializes the accumulator.
- `n = 100` sets the upper limit.
- The `for` loop starts at 1 and continues while `i <= n`.
- `sum += i` adds the current value of `i` to `sum`.
- `printf()` displays the result.

### Compile and run in the Linux terminal

Save the source as `sum1ton.c`, then run:

```bash
gcc sum1ton.c -o sum1ton
./sum1ton
```

Expected output for `n = 100`:

```text
Sum of numbers from 1 to 100 is 5050
```

The screenshots show the same basic workflow using `gcc` and executing the generated `a.out` file.

## 10. RISC-V connection

A RISC-V RV64 integer register is 64 bits wide. Signed and unsigned interpretations are important when selecting instructions and interpreting results.

Examples of relevant RISC-V instruction families:

- `ADD` – integer addition.
- `SUB` – integer subtraction.
- `SLT` – signed less-than comparison.
- `SLTU` – unsigned less-than comparison.
- `LW` / `LD` – load a 32-bit word / 64-bit doubleword, with sign extension to the register width for `LW`.
- `LWU` – load a 32-bit word with zero extension.

The bit pattern itself does not carry a signed/unsigned label. The instruction and the program's interpretation determine how it is treated.

## 11. Key takeaways

1. Unsigned values represent zero and positive integers.
2. Signed two's-complement values represent negative, zero, and positive integers.
3. To find a negative value: invert the bits and add one.
4. In a 64-bit two's-complement value, bit 63 is the sign bit.
5. A leading `0` indicates a non-negative value; a leading `1` indicates a negative value.
6. The signed 64-bit range is \(-2^{63}\) to \(2^{63}-1\).
7. RV64 uses 64-bit integer registers.
8. C provides `int64_t` and `uint64_t` for exact-width signed and unsigned integers.

## 12. Self-check questions

1. What is the difference between unsigned and signed integers?
2. What are the three steps to calculate a two's-complement negative value?
3. Find the 8-bit two's-complement representation of -9.
4. What does the MSB indicate in a two's-complement signed number?
5. What is the minimum signed 64-bit integer?
6. Why can the same 64-bit pattern represent different values depending on signedness?
7. What is the output of the sum program when `n = 10`?

---

*Training note: These notes are based on the supplied L2 class screenshots. The C sum exercise is included as practical context shown in the screenshots. The signed-number explanations expand the two's-complement concepts for revision.*
