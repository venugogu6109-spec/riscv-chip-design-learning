# L2 – Memory Allocation for Double-Words

## Learning objectives

This lesson explains how a 64-bit RISC-V register value relates to byte-addressable memory and how an array of doublewords occupies consecutive memory locations.

After completing this lesson, you should be able to:

- Explain why a 64-bit value contains 8 bytes.
- Understand byte-addressed memory.
- Relate byte addresses such as `m[0]`, `m[8]`, and `m[16]` to consecutive doublewords.
- Understand how an array of three doublewords occupies 24 bytes.
- Connect memory layout with the RV64 register width.

---

## 1. RV64 registers and memory allocation

![RV64 register width and memory allocation](images/01-rv64-register-to-memory-byte-addresses.webp)

The slide begins with a 64-bit binary value and shows how it is associated with 64-bit registers and memory.

### What is a byte?

A byte contains 8 bits.

```text
1 byte = 8 bits
1 doubleword = 64 bits = 8 bytes
```

For RV64, the integer register width (XLEN) is 64 bits. A 64-bit register can therefore hold one 64-bit value, which occupies 8 bytes when stored in memory.

### Byte-addressable memory

In a byte-addressable memory system, every individual byte has its own address.

For example:

| Address | Stored unit |
|---|---|
| `m[0]` | 1 byte |
| `m[1]` | 1 byte |
| `m[2]` | 1 byte |
| ... | ... |
| `m[7]` | 1 byte |
| `m[8]` | 1 byte |

The address increases by one for each byte.

A doubleword is 8 bytes long. Therefore, if one doubleword begins at byte address `m[0]`, the next doubleword can begin at `m[8]`, and the next at `m[16]`.

```text
Doubleword 0: m[0]  through m[7]   = 8 bytes
Doubleword 1: m[8]  through m[15]  = 8 bytes
Doubleword 2: m[16] through m[23]  = 8 bytes
```

The key idea is that a 64-bit value is made of eight 8-bit bytes, while memory addresses identify those bytes individually.

---

## 2. Mapping a 64-bit value into memory bytes

![Byte map of a 64-bit value](images/02-memory-byte-map-and-doubleword-addressing.webp)

The slide separates a 64-bit binary value into eight groups. Each group contains 8 bits, so each group represents one byte.

For example, a 64-bit value can be written as:

```text
01110010 00011111 01001001 01001100
01011000 10001100 10111101 10111111
```

There are eight groups:

- Group 1: `01110010`
- Group 2: `00011111`
- Group 3: `01001001`
- Group 4: `01001100`
- Group 5: `01011000`
- Group 6: `10001100`
- Group 7: `10111101`
- Group 8: `10111111`

Each group is 8 bits, or 1 byte.

### Why does the next doubleword start at address 8?

Assume a doubleword begins at byte address 0.

- Its first byte is at address 0.
- Its second byte is at address 1.
- Its eighth byte is at address 7.
- The next free byte address is 8.

Therefore, the next doubleword begins at address 8.

The following doubleword begins at address 16.

### Important: byte order (endianness)

The order in which bytes of a multi-byte value are placed in memory is called **endianness**.

RISC-V systems commonly use little-endian memory ordering: the least significant byte is stored at the lowest address. The byte-address spacing shown in this lesson (`0`, `8`, `16`) is independent of the byte order. The exact byte-to-value mapping must take endianness into account.

---

## 3. Example: an array of three doublewords

![Array M of three doublewords](images/03-array-of-three-doublewords.webp)

The final slide applies the memory-address rule to an array named `M` containing three doubleword elements.

If each element is 64 bits:

```text
Size of one element = 64 bits
                    = 8 bytes

Number of elements = 3

Total memory        = 3 × 8
                    = 24 bytes
```

The elements occupy these byte ranges:

| Array element | Starting byte address | Byte range | Size |
|---|---:|---|---:|
| `M[0]` | 0 | 0–7 | 8 bytes |
| `M[1]` | 8 | 8–15 | 8 bytes |
| `M[2]` | 16 | 16–23 | 8 bytes |

The slide labels the three doubleword locations using byte positions 0–7, 8–15, and 16–23.

### C example

```c
#include <stdint.h>

int main(void) {
    uint64_t M[3];

    M[0] = 100;
    M[1] = 200;
    M[2] = 300;

    return 0;
}
```

`uint64_t` is an unsigned integer type that is exactly 64 bits wide when provided by the implementation.

For this array:

- `M[0]` occupies 8 bytes.
- `M[1]` occupies the next 8 bytes.
- `M[2]` occupies the next 8 bytes.
- Total array storage is 24 bytes.

The C language guarantees that array elements are stored contiguously. For this 64-bit element type, the element addresses differ by 8 bytes.

---

## 4. RISC-V load and store instructions

On RV64, the `ld` and `sd` instructions transfer a doubleword between a register and memory.

### Store doubleword – `sd`

```asm
sd x10, 0(x11)
```

Meaning:

- Take the 64-bit value in register `x10`.
- Store it in memory beginning at the address held in `x11` plus offset 0.

### Load doubleword – `ld`

```asm
ld x12, 0(x11)
```

Meaning:

- Read 8 bytes from memory beginning at the address held in `x11` plus offset 0.
- Place the loaded 64-bit value into register `x12`.

The base register plus immediate offset is used to calculate the effective memory address.

---

## 5. Quick calculation practice

**Question 1:** How many bytes are in 64 bits?

```text
64 ÷ 8 = 8 bytes
```

**Question 2:** What is the starting byte address of the second doubleword if the first starts at address 0?

```text
0 + 8 = 8
```

**Question 3:** What is the starting byte address of the third doubleword?

```text
0 + (2 × 8) = 16
```

**Question 4:** How much memory does an array of 5 doublewords require?

```text
5 × 8 = 40 bytes
```

---

## 6. Key learning outcomes

- A byte contains 8 bits.
- A doubleword contains 64 bits, equal to 8 bytes.
- RV64 integer registers are 64 bits wide.
- Memory is byte-addressable: each byte has its own address.
- Consecutive doublewords begin 8 bytes apart when laid out contiguously.
- Three doublewords occupy 24 bytes.
- RISC-V `ld` loads a doubleword from memory, and `sd` stores a doubleword to memory.
- Endianness determines the order in which the bytes of a multi-byte value are stored.

---

## 7. Self-check questions

1. How many bits are present in one byte?
2. How many bytes are present in one doubleword?
3. Why does the second doubleword start 8 bytes after the first?
4. What byte-address range is occupied by a doubleword starting at address 8?
5. How many bytes are required for an array of 3 doublewords?
6. What does byte-addressable memory mean?
7. What is endianness?
8. What is the purpose of the RISC-V `ld` instruction?
9. What is the purpose of the RISC-V `sd` instruction?
10. What is the difference between a 64-bit register and a byte-addressed memory location?

---

*Training note: This README is based on the three supplied class screenshots. It expands the diagrams into address calculations, a C array example, and RV64 load/store examples for revision.*
