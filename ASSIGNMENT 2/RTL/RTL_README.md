# RTL – TL-Verilog Source Code

## 1. Overview

This folder contains the TL-Verilog source code for **Assignment 2: Student-ID-Based Pipelined Arithmetic**.

The design is implemented using the Makerchip IDE. It uses a two-stage pipeline to perform multiplication followed by addition.

## 2. Student Details

| Detail | Information |
|---|---|
| Full Roll Number | 25EG504H06 |
| Student ID Used | 50406 |
| Assignment | Assignment 2 |
| Language | TL-Verilog |
| Platform | Makerchip IDE |

### Why I used 50406

My official college roll number is **25EG504H06**.

As per the assignment question, the calculations are based on a five-digit Student ID. Therefore, I selected **50406** from my full roll number.

The five digits used are:

`5 0 4 0 6`

## 3. Student ID-Based Calculations

| Parameter | Calculation | Value |
|---|---|---:|
| A | First two digits | 50 |
| B | Middle digit | 4 |
| C | Last two digits | 06 = 6 |
| D | Sum of all digits (5+0+4+0+6) | 15 |

## 4. Arithmetic Operation

The last digit of Student ID `50406` is **6**.

According to the assignment rules, the selected arithmetic operation is:

\[
Y = (A \times B) + C
\]

Substituting the values:

\[
Y = (50 \times 4) + 6
\]

\[
Y = 200 + 6 = 206
\]

**Expected Output: 206 (Decimal) = `16'h00CE`**

## 5. Pipeline Architecture

The second-last digit of the Student ID is **0**. Therefore, a two-stage pipeline is selected.

### Stage 1 – Multiplication

- Operation: `Product = A × B`
- Calculation: `50 × 4`
- Output: `200`
- Hexadecimal: `16'h00C8`

### Stage 2 – Addition

- Operation: `Result = Product + C`
- Calculation: `200 + 6`
- Output: `206`
- Hexadecimal: `16'h00CE`

## 6. Valid Control

The first digit of the Student ID is **5**.

According to the assignment rules, digits 3, 4 and 5 select alternate-cycle valid control.

Expected valid pattern:

```text
1, 0, 1, 0, 1, 0, ...
```

The RTL uses the reset signal and cycle-counter bit to generate the valid input. The exact phase and cycle alignment should be confirmed from the Makerchip waveform.

## 7. Source Code Explanation

The source file is:

`assignment2.tlv`

### Pipeline declaration

```tlv
|calc
```

Creates a pipeline named `calc` containing the input and arithmetic stages.

### Stage @0 – Input Configuration

```tlv
@0
   $reset = *reset;

   // Student ID: 50406
   $A[7:0] = 8'd50;
   $B[7:0] = 8'd4;
   $C[7:0] = 8'd6;

   // Accept alternate cycles
   $valid_in = !$reset && !(*cyc_cnt[0]);
```

**Explanation:**

- Reads the reset signal.
- Assigns A = 50, B = 4 and C = 6.
- Generates the alternate-cycle valid input.
- Prevents valid input during reset.

### Stage @1 – Multiplication

```tlv
@1
   // Stage 1: Multiplication
   $product[15:0] = $A * $B;
   $valid_stage1 = $valid_in;
```

**Explanation:**

- Multiplies A and B.
- Calculates `50 × 4 = 200`.
- Passes the valid signal to the next stage.

### Stage @2 – Addition

```tlv
@2
   // Stage 2: Addition
   $result[15:0] = $product + $C;
   $valid_out = $valid_stage1;
```

**Explanation:**

- Adds C to the multiplication result.
- Calculates `200 + 6 = 206`.
- Produces the output valid signal.

### Expected Result Check

```tlv
*failed = $valid_out && ($result != 16'd206);
```

**Explanation:**

Checks the result whenever the output is valid. If the result is not 206, the failure signal is asserted.

### Simulation Control

```tlv
*passed = *cyc_cnt > 40;
```

Sets the simulation pass indicator after the cycle counter exceeds 40. This condition alone does not verify every arithmetic output; the failure signal and waveform must also be checked.

## 8. Makerchip RTL Screenshot

The image below is the Makerchip TL-Verilog implementation screenshot. Keep the image in this folder with the exact filename `rtl-code.png`.

![Makerchip TL-Verilog RTL source code](rtl-code.png)

**Image path:** `ASSIGNMENT 2/RTL/rtl-code.png`

## 9. Expected Output Summary

| Signal | Expected Value |
|---|---:|
| A | 50 |
| B | 4 |
| C | 6 |
| Product | 200 |
| Result | **206** |
| Product (Hex) | `00C8` |
| Result (Hex) | `00CE` |

## 10. Folder Structure

```text
RTL/
├── README.md
├── assignment2.tlv
└── rtl-code.png
```

## 11. Conclusion

In this assignment, I used my official roll number **25EG504H06** and selected **50406** as the five-digit Student ID for the calculations.

Based on the assignment rules, I implemented:

- Two-stage pipelined arithmetic.
- Stage 1: Multiplication.
- Stage 2: Addition.
- Alternate-cycle valid control.
- Expected output: **206**.

The design is written in TL-Verilog and implemented using the Makerchip IDE.
