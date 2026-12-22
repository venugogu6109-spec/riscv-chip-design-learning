# ASSIGNMENT 2 – Student ID Based Pipelined Arithmetic Using TL-Verilog

## 1. Student Details

| Detail | Information |
|---|---|
| Full Roll Number | **25EG504H06** |
| Student ID Used for Calculation | **50406** |
| Assignment | Assignment 2 |
| Language | TL-Verilog |
| Platform | Makerchip IDE |

## 2. Explanation of Student ID Selection

My official college roll number is **25EG504H06**.

As per the assignment question, the calculation is based on a five-digit Student ID. Therefore, I have taken **50406** from my full roll number `25EG504H06` for the assignment calculations.

The five digits used are:

- First digit: 5
- Second digit: 0
- Third digit: 4
- Fourth digit: 0
- Fifth digit: 6

**Student ID considered for this assignment: 50406**

## 3. Student ID-Based Parameter Calculation

Based on Student ID `50406`:

| Parameter | Calculation | Value |
|---|---|---:|
| A | First two digits | 50 |
| B | Middle digit | 4 |
| C | Last two digits | 06 = 6 |
| D | Sum of all five digits (5+0+4+0+6) | 15 |

Therefore:

- A = 50
- B = 4
- C = 6
- D = 15

## 4. Arithmetic Operation Selection

According to the last digit of my Student ID:

- Last digit = 6
- For IDs ending in 6 or 7, the assigned arithmetic operation is:

**Y = (A × B) + C**

Substituting the calculated values:

Y = (50 × 4) + 6

Y = 200 + 6

**Final Expected Result: Y = 206**

## 5. Pipeline Depth Selection

The second-last digit of my Student ID is **0**.

According to the assignment rules:

- 0, 1, 2 → 2 pipeline stages
- 3, 4, 5 → 3 pipeline stages
- 6, 7, 8, 9 → 4 pipeline stages

Therefore, my design uses a **2-stage pipeline**.

### Pipeline Architecture

**Stage 1 – Multiplication**

`Product = A × B`

`Product = 50 × 4 = 200`

**Stage 2 – Addition**

`Y = Product + C`

`Y = 200 + 6 = 206`

## 6. Valid Control Selection

The first digit of my Student ID is **5**.

According to the assignment rules:

- 0, 1, 2 → Accept every cycle
- 3, 4, 5 → Accept alternate cycles
- 6, 7, 8, 9 → Accept only when enable = 1

Therefore, my design uses **alternate-cycle valid control**.

Expected valid pattern:

`1, 0, 1, 0, 1, 0, ...`

## 7. Final Assignment Configuration

| Assignment Requirement | Selected Configuration |
|---|---|
| Full Roll Number | 25EG504H06 |
| Student ID Used | 50406 |
| A | 50 |
| B | 4 |
| C | 6 |
| D | 15 |
| Arithmetic Operation | Y = (A × B) + C |
| Pipeline Depth | 2 Stages |
| Valid Control | Alternate Cycles |
| Expected Output | **206 (Decimal)** |
| Expected Output | **CE (Hexadecimal)** |

## 8. Assignment Implementation

The design is implemented using **TL-Verilog** in the Makerchip IDE.

The two pipeline stages are:

1. Multiplication: Calculates A × B.
2. Addition: Adds C to the multiplication result.

The simulation is performed using the Makerchip environment, which generates and simulates the hardware design.
9. Project Files and Direct Links

RTL Implementation

RTL README

TL-Verilog Source Code

RTL Code Screenshot

Stage 1 – Multiplication

Stage 1 README

Stage 1 Screenshot

Stage 2 – Addition

Stage 2 README

Stage 2 Screenshot

Simulation

Simulation README

Simulation Waveform

Documentation

Manual Calculation

Cycle-by-Cycle Analysis

## 9. Folder Structure

```text
ASSIGNMENT 2/
│
├── README.md
│
├── RTL/
│   └── assignment2.tlv
│
├── Stage-1-Multiplication/
│   ├── README.md
│   └── stage1.png
│
├── Stage-2-Addition/
│   ├── README.md
│   └── stage2.png
│
├── Simulation/
│   ├── README.md
│   └── waveform.png
│
└── Documentation/
    ├── Manual-Calculation.md
    └── Cycle-by-Cycle-Analysis.md
```

## 10. Conclusion

For Assignment 2, I used my official roll number **25EG504H06** and selected **50406** as the five-digit Student ID for the calculations, following the assignment question.

Based on this ID, I derived the arithmetic operation, pipeline depth, and valid-control condition.

The final arithmetic expression is:

**Y = (50 × 4) + 6 = 206**

This assignment demonstrates student-ID-based parameter selection, pipelined arithmetic implementation, valid-cycle control, and simulation using TL-Verilog and Makerchip.
