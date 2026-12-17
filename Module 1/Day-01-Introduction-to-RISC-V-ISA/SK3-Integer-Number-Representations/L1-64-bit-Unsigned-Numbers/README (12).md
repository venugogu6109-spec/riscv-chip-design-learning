# L1 – 64-bit Unsigned Numbers

## Learning objectives

By the end of this lesson, you should be able to:

- Explain why computers represent data using binary.
- Distinguish a bit, byte, word, and doubleword.
- Calculate how many bit patterns can be represented by *n* bits.
- Explain the unsigned range of a 64-bit value.
- Convert a binary bit pattern into its unsigned decimal value.
- Relate 64-bit values to the RISC-V RV64 architecture.

---

## 1. Integer and floating-point operations in a processor

![Overview of integer and floating-point operations](images/01-riscv-integer-and-floating-point-operations.webp)

The slide introduces two broad categories of arithmetic:

- **Integer operations** work with whole-number values, such as 7, 25, or 1000. Examples include addition, multiplication, and division.
- **Floating-point operations** work with values that may contain a fractional part, such as 3.14 or 0.125.

A processor implementation contains hardware that carries out instructions. The assembler translates assembly-language instructions into machine-code bit patterns that the processor can decode and execute.

**RISC-V connection:** RV64I is the 64-bit base integer instruction set. Floating-point instructions are provided by optional extensions such as F (single precision) and D (double precision). Integer and floating-point values have different representations and instruction groups.

## 2. Humans use decimal; computers use binary

![Decimal and binary representation](images/02-decimal-vs-binary-representation.webp)

People commonly write numbers in base 10 (decimal), using digits 0 through 9. Digital hardware represents information with two states, conventionally written as 0 and 1. This is the binary number system (base 2).

Each binary digit is a **bit**. A bit can hold either 0 or 1.

For example:

- Decimal `5` is binary `101`.
- Decimal `10` is binary `1010`.
- Binary `1010` means \(1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 0 \times 2^0 = 10\).

The binary sequence is a representation of a value. The same sequence can have a different meaning depending on its interpretation, such as unsigned integer, signed integer, or part of an instruction.

## 3. Bit, byte, word, and doubleword

![Byte, word, and doubleword layout](images/03-byte-word-and-doubleword-layout.webp)

The slide groups bits into familiar storage units:

| Unit | Size |
|---|---:|
| Bit | 1 bit |
| Byte | 8 bits |
| 32-bit word | 4 bytes |
| 64-bit doubleword | 8 bytes |

In the RV64 context, the architectural integer register width (XLEN) is 64 bits. A 64-bit value therefore contains 64 individual bits, numbered from bit 0 (least significant bit, LSB) to bit 63 (most significant bit, MSB).

**Terminology note:** “Word” can mean different widths in different architectures and contexts. In RISC-V, the term *word* in instruction names such as `LW` refers to 32 bits, while a *doubleword* is 64 bits. The slide uses the 4-byte word / 8-byte doubleword convention.

## 4. How many patterns can n bits represent?

![Two-, three-, and four-bit combinations](images/04-binary-patterns-for-2-3-and-4-bits.webp)

Every bit has two possible values: 0 or 1. If there are *n* independent bits, the total number of possible bit patterns is:

\[
2^n
\]

Examples:

| Number of bits | Number of patterns | Unsigned range |
|---:|---:|---:|
| 2 | \(2^2 = 4\) | 0 to 3 |
| 3 | \(2^3 = 8\) | 0 to 7 |
| 4 | \(2^4 = 16\) | 0 to 15 |
| 8 | \(2^8 = 256\) | 0 to 255 |
| 64 | \(2^{64}\) | 0 to \(2^{64}-1\) |

For *n* bits, the smallest unsigned value is all zeros and the largest is all ones.

## 5. Number of patterns in a 64-bit register

![RV64 has 2 to the power 64 possible patterns](images/05-number-of-patterns-in-rv64.webp)

A 64-bit register can hold:

\[
2^{64} = 18,446,744,073,709,551,616
\]

different bit patterns.

When interpreted as an **unsigned** integer, those patterns represent every integer from:

\[
0 \quad \text{through} \quad 2^{64}-1
\]

Therefore, the maximum unsigned 64-bit value is:

\[
2^{64}-1 = 18,446,744,073,709,551,615
\]

There are \(2^{64}\) patterns, but the maximum value is one less because counting starts at zero.

## 6. Understanding the place value of each bit

![Binary positional weights](images/06-binary-place-value-expansion.webp)

Each bit position has a power-of-two weight:

- Bit 0 has weight \(2^0 = 1\).
- Bit 1 has weight \(2^1 = 2\).
- Bit 2 has weight \(2^2 = 4\).
- …
- Bit 63 has weight \(2^{63}\).

To convert an unsigned binary value to decimal, multiply each bit by its positional weight and add the results:

\[
N = b_{63}2^{63} + b_{62}2^{62} + \cdots + b_1 2^1 + b_0 2^0
\]

Here each \(b_i\) is either 0 or 1. A bit set to 0 contributes nothing; a bit set to 1 contributes its power-of-two weight.

**Small example:** `1011₂`

\[
1(2^3)+0(2^2)+1(2^1)+1(2^0)=8+0+2+1=11
\]

## 7. Minimum and maximum unsigned values

![Zero and a large 64-bit unsigned value](images/07-zero-and-maximum-example.webp)

For a 64-bit unsigned integer:

- Minimum: `0000...0000` (64 zero bits) = 0.
- Maximum: `1111...1111` (64 one bits) = \(2^{64}-1\).

The range is inclusive: both 0 and the maximum value are representable.

## 8. The complete unsigned 64-bit range

![Unsigned 64-bit range and maximum value](images/08-unsigned-64-bit-range.webp)

The unsigned 64-bit range is:

\[
\boxed{0 \leq N \leq 18,446,744,073,709,551,615}
\]

The maximum value is also written in hexadecimal as:

```text
0xFFFFFFFFFFFFFFFF
```

Each hexadecimal digit represents four binary bits. Therefore, 16 hexadecimal `F` digits represent 64 one-bits.

### What happens when an unsigned value overflows?

If arithmetic is performed in a fixed 64-bit width, a result that exceeds the maximum wraps around modulo \(2^{64}\) when only the low 64 bits are retained.

For example:

\[
(2^{64}-1)+1 \equiv 0 \pmod {2^{64}}
\]

This is unsigned wraparound. It is important to distinguish the mathematical result from the fixed-width result stored in a 64-bit register.

## 9. What about negative numbers?

![Transition to the topic of negative numbers](images/09-transition-to-negative-numbers.webp)

This slide introduces the next question: how can a computer represent negative values?

An unsigned interpretation uses all 64 bits for magnitude and represents only non-negative integers. Signed integer representation uses a convention—RISC-V uses two's complement—to represent both positive and negative values.

For 64-bit two's-complement signed integers, the range is:

\[
-2^{63} \quad \text{through} \quad 2^{63}-1
\]

The same 64-bit pattern can be interpreted differently depending on whether the program treats it as signed or unsigned. This is why signedness matters in C programs and when reading register values.

---

## 10. Practical C examples

### Example A: Display the maximum `uint64_t`

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void) {
    uint64_t value = UINT64_MAX;

    printf("Maximum unsigned 64-bit value: %" PRIu64 "\n", value);
    printf("Hexadecimal: 0x%" PRIX64 "\n", value);

    return 0;
}
```

Expected output:

```text
Maximum unsigned 64-bit value: 18446744073709551615
Hexadecimal: 0xFFFFFFFFFFFFFFFF
```

### Example B: Observe unsigned wraparound

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void) {
    uint64_t value = UINT64_MAX;
    value = value + 1;

    printf("After adding 1: %" PRIu64 "\n", value);
    return 0;
}
```

Expected output:

```text
After adding 1: 0
```

For an unsigned integer type, C defines arithmetic modulo one more than the maximum representable value. This example demonstrates the wraparound of `uint64_t`.

### Compile and run on a RISC-V Linux toolchain

```bash
riscv64-unknown-elf-gcc -march=rv64i -mabi=lp64 -O0 unsigned64.c -o unsigned64.elf
```

The `riscv64-unknown-elf` toolchain is commonly used for bare-metal programs. A hosted program using standard C library output may require a suitable runtime or simulator environment. On a normal Linux host, you can first test the examples with:

```bash
gcc unsigned64.c -o unsigned64
./unsigned64
```

To inspect the generated RISC-V instructions:

```bash
riscv64-unknown-elf-objdump -d unsigned64.elf
```

## 11. Key takeaways

1. A bit stores either 0 or 1.
2. Eight bits make one byte.
3. A 64-bit doubleword contains 8 bytes.
4. *n* bits provide \(2^n\) possible patterns.
5. An unsigned 64-bit integer ranges from 0 to \(2^{64}-1\).
6. The maximum unsigned 64-bit value is `18446744073709551615`.
7. The same bit pattern can have different meanings under signed and unsigned interpretations.
8. In RV64, the integer register width is 64 bits.

## 12. Self-check questions

1. How many values can be represented by 8 bits?
2. What is the maximum unsigned value of a 16-bit number?
3. How many bytes are in a 64-bit doubleword?
4. Why does a 64-bit unsigned value have a maximum of \(2^{64}-1\), not \(2^{64}\)?
5. What is the hexadecimal representation of 64 one-bits?
6. What happens when `UINT64_MAX` is incremented by one?

---

*Training note: These notes explain the concepts shown in the supplied L1 class screenshots and add C examples for practice. The practical examples are supplementary exercises, not claims that every command appeared in the class recording.*
