# L3 – Load, Add and Store Instructions

## Learning objectives

This lesson connects RV64 registers, byte-addressed memory, and basic integer instructions. It explains how a program:

1. Loads a 64-bit value from memory into a register.
2. Adds two register values.
3. Stores the result back to memory.

You will also learn the instruction fields used by the RISC-V I-type, R-type, and S-type formats.

---

## 1. The example: load a doubleword

![Load doubleword example](images/01-load-doubleword-addressing-example.webp)

The first instruction in the example is:

```asm
ld x8, 16(x23)
```

`ld` means **load doubleword**. On RV64, a doubleword is 64 bits (8 bytes).

The instruction has three important parts:

| Part | Meaning |
|---|---|
| `ld` | Load a 64-bit value from memory |
| `x8` | Destination register (`rd`) |
| `16(x23)` | Memory address = value in `x23` + 16-byte offset |

The slide states that register `x23` contains decimal zero. Therefore:

```text
Effective address = x23 + immediate
                  = 0 + 16
                  = 16
```

The processor reads 8 bytes beginning at byte address 16 and places the loaded 64-bit value in `x8`.

From the previous lesson, an array of doublewords begins at byte addresses 0, 8, and 16. Therefore, address 16 is the start of the third doubleword (`M[2]`) when the array base is address 0.

> Important: `16(x23)` means base-register value plus offset. It does not mean “register x23 plus register x16”.

---

## 2. I-type format: encoding the load instruction

![I-type instruction fields](images/02-i-type-load-instruction-fields.webp)

The `ld` instruction uses the I-type instruction format.

The 32-bit I-type format contains these fields:

| Field | Bit positions | Purpose |
|---|---:|---|
| `imm[11:0]` | 31–20 | 12-bit signed immediate offset |
| `rs1` | 19–15 | Base/source register |
| `funct3` | 14–12 | Selects the load operation |
| `rd` | 11–7 | Destination register |
| `opcode` | 6–0 | Identifies the instruction class |

For `ld x8, 16(x23)`:

- `rd = x8`: destination register.
- `rs1 = x23`: base-address register.
- `imm = 16`: byte offset.
- `funct3` identifies the doubleword load operation.
- `opcode` identifies the load instruction class.

The processor calculates the effective address by adding the sign-extended immediate to the value in `rs1`.

```text
Effective address = contents(rs1) + sign-extended immediate
```

For this example:

```text
Effective address = contents(x23) + 16
```

---

## 3. Add instruction: operate on registers

![ADD instruction example](images/03-add-instruction-and-register-operands.webp)

After loading the memory value into `x8`, the example executes:

```asm
add x8, x24, x8
```

The general syntax is:

```asm
add rd, rs1, rs2
```

| Operand | Role | In this example |
|---|---|---|
| `rd` | Destination register | `x8` |
| `rs1` | First source register | `x24` |
| `rs2` | Second source register | `x8` |

The operation is:

```text
x8 = x24 + x8
```

The old value of `x8` (the value loaded from memory) is added to the value in `x24`. The result is written back into `x8`.

### Simple numerical illustration

Suppose:

```text
Value loaded into x8 = 100
Value in x24          = 25
```

Then:

```asm
add x8, x24, x8
```

produces:

```text
x8 = 25 + 100
x8 = 125
```

The example values above are only to illustrate the addition; the actual register contents depend on the program state.

---

## 4. R-type format: encoding the ADD instruction

![R-type instruction format](images/04-r-type-instruction-format.webp)

The `add` instruction uses the R-type format. Its 32 bits are divided into:

| Field | Bit positions | Purpose |
|---|---:|---|
| `funct7` | 31–25 | Further identifies the operation |
| `rs2` | 24–20 | Second source register |
| `rs1` | 19–15 | First source register |
| `funct3` | 14–12 | Further identifies the operation |
| `rd` | 11–7 | Destination register |
| `opcode` | 6–0 | Identifies the instruction class |

For `add x8, x24, x8`:

- `rd = x8`
- `rs1 = x24`
- `rs2 = x8`
- `funct3` and `funct7` select integer addition.
- `opcode` identifies the register-register operation class.

Unlike the I-type load instruction, the R-type ADD instruction gets both operands from registers. It does not use a memory offset.

---

## 5. Store the result: SD instruction

![Store doubleword example](images/05-store-doubleword-and-memory-update.webp)

The final instruction is:

```asm
sd x8, 8(x23)
```

`sd` means **store doubleword**. It copies the 64-bit value in a register into memory.

The general syntax is:

```asm
sd rs2, offset(rs1)
```

| Part | Meaning |
|---|---|
| `sd` | Store a 64-bit value |
| `x8` | Data register (`rs2`) |
| `8(x23)` | Destination memory address = contents of `x23` + 8 |

Because `x23` contains zero:

```text
Effective address = 0 + 8
                  = 8
```

The processor writes the 64-bit value from `x8` into the 8 bytes beginning at byte address 8.

If the array base is address 0, address 8 is the start of the second doubleword (`M[1]`).

The `sd` instruction does not put the memory address into `x8`. It stores the contents of `x8` at the calculated memory address.

---

## 6. S-type format: encoding the STORE instruction

![S-type instruction format](images/06-s-type-store-instruction-format.webp)

The `sd` instruction uses the S-type format. Unlike I-type, its 12-bit immediate is split into two parts.

| Field | Bit positions | Purpose |
|---|---:|---|
| `imm[11:5]` | 31–25 | Upper 7 bits of the immediate |
| `rs2` | 24–20 | Register containing the data to store |
| `rs1` | 19–15 | Base-address register |
| `funct3` | 14–12 | Selects the store width |
| `imm[4:0]` | 11–7 | Lower 5 bits of the immediate |
| `opcode` | 6–0 | Identifies the store instruction class |

For `sd x8, 8(x23)`:

- `rs2 = x8`: data being stored.
- `rs1 = x23`: base-address register.
- Immediate offset = 8 bytes.
- `funct3` selects a doubleword store.
- `opcode` identifies the store instruction class.

The two immediate pieces are joined by the processor to reconstruct the signed 12-bit offset.

---

## 7. Full instruction sequence: load → add → store

The complete example is:

```asm
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

Assume `x23 = 0`.

### Step-by-step execution

| Step | Instruction | What happens |
|---:|---|---|
| 1 | `ld x8, 16(x23)` | Load 8 bytes from address 16 into `x8` |
| 2 | `add x8, x24, x8` | Add `x24` and `x8`; keep the result in `x8` |
| 3 | `sd x8, 8(x23)` | Store the result from `x8` at address 8 |

### Memory view

Assuming the array begins at address 0:

| Doubleword | Starting byte address | Action in this example |
|---|---:|---|
| `M[0]` | 0 | Not accessed by these three instructions |
| `M[1]` | 8 | Receives the final result |
| `M[2]` | 16 | Supplies the value loaded in step 1 |

In simple pseudocode, the sequence is similar to:

```c
M[1] = M[2] + value_in_x24;
```

This is a conceptual equivalent. The actual assembly uses registers and explicit memory instructions.

---

## 8. Important differences: LD, ADD, and SD

| Instruction | Main purpose | Reads | Writes |
|---|---|---|---|
| `ld` | Load doubleword | Memory | Register |
| `add` | Add register values | Two registers | Register |
| `sd` | Store doubleword | Register | Memory |

Remember:

- `ld`: memory → register.
- `add`: register + register → register.
- `sd`: register → memory.

---

## 9. Key learning outcomes

- `ld` loads 64 bits (8 bytes) from memory into a register.
- `sd` stores 64 bits (8 bytes) from a register into memory.
- `add` performs integer addition using two source registers.
- The effective address is calculated using a base register plus an immediate offset.
- I-type instructions contain a 12-bit immediate in one field.
- R-type instructions contain two source-register fields and no immediate.
- S-type instructions split the 12-bit immediate into two fields.
- Instruction fields specify the operation, source registers, destination register, and immediate value.

---

## 10. Self-check questions

1. What does `ld` do?
2. What does `sd` do?
3. How many bytes are transferred by `ld` on RV64?
4. What is the effective address of `ld x8, 16(x23)` when `x23 = 0`?
5. What does `add x8, x24, x8` calculate?
6. Which register contains the data for `sd x8, 8(x23)`?
7. Which instruction format is used by `ld`?
8. Which instruction format is used by `add`?
9. Which instruction format is used by `sd`?
10. Why is the S-type immediate split into two bit fields?

---

*Training note: This README is based on the six supplied class screenshots. The examples expand the lecture diagrams into instruction operand explanations, effective-address calculations, instruction formats, and a complete load–add–store sequence.*
