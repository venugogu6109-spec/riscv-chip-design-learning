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

As the assignment requires a five-digit Student ID, I have used **50406** from my full roll number for the calculations.

The five digits are:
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

The last digit of the Student ID is **6**.

According to the assignment rules:
- IDs ending in 0 or 1: `Y = (A + B) × C`
- IDs ending in 2 or 3: `Y = (A - B) × C`
- IDs ending in 4 or 5: `Y = (A + B) × C + D`
- IDs ending in 6 or 7: `Y = (A × B) + C`
- IDs ending in 8 or 9: `Y = (A + B + C) × D`

Therefore, the selected arithmetic operation is:

**Y = (A × B) + C**

Substituting the calculated values:

```text
Y = (50 × 4) + 6
Y = 200 + 6
Y = 206
```

**Final Expected Result: 206 decimal = 00CE hexadecimal.**

## 5. Pipeline Depth Selection

The second-last digit of the Student ID is **0**.

According to the assignment rules:
- 0, 1, 2 → 2 pipeline stages
- 3, 4, 5 → 3 pipeline stages
- 6, 7, 8, 9 → 4 pipeline stages

Therefore, this design uses a **2-stage pipeline**.

### Pipeline Architecture

**Stage 1 – Multiplication**

```text
Product = A × B
Product = 50 × 4
Product = 200
```

**Stage 2 – Addition**

```text
Y = Product + C
Y = 200 + 6
Y = 206
```

## 6. Valid Control Selection

The first digit of the Student ID is **5**.

According to the assignment rules:
- 0, 1, 2 → Accept every cycle
- 3, 4, 5 → Accept alternate cycles
- 6, 7, 8, 9 → Accept only when enable = 1

Therefore, this design uses **alternate-cycle valid control**.

Expected valid pattern:

```text
1, 0, 1, 0, 1, 0, ...
```

The exact phase and cycle alignment should be confirmed using the Makerchip simulation waveform.

## 7. Final Assignment Configuration

| Assignment Requirement | Selected Configuration |
|---|---|
| Full Roll Number | 25EG504H06 |
| Student ID Used | 50406 |
| A | 50 |
| B | 4 |
| C | 6 |
| D | 15 |
| Arithmetic Operation | `Y = (A × B) + C` |
| Pipeline Depth | 2 Stages |
| Valid Control | Alternate Cycles |
| Expected Output | **206 (Decimal)** |
| Expected Output | **00CE (Hexadecimal)** |

## 8. Assignment Implementation

The design is implemented using **TL-Verilog** in the Makerchip IDE.

The two pipeline stages are:
1. **Multiplication:** Calculates `A × B`.
2. **Addition:** Adds `C` to the multiplication result.

The design is simulated in the Makerchip environment. The RTL source, stage explanations, and simulation evidence are organized in the folders linked below.

## 9. Project Files – Direct Links

> These are relative GitHub links. They open the corresponding files after you upload them using the exact folder and file names shown below.

### RTL Implementation
- [Open RTL Folder](RTL/)
- [Open RTL README](RTL/README.md)
- [Open TL-Verilog Source Code](RTL/assignment2.tlv)
- [View RTL Code Screenshot](RTL/rtl-code.png)

### Stage 1 – Multiplication
- [Open Stage 1 Folder](Stage-1-Multiplication/)
- [Open Stage 1 README](Stage-1-Multiplication/README.md)
- [View Stage 1 Screenshot](Stage-1-Multiplication/stage1.png)
- [View Stage 1 Waveform](Stage-1-Multiplication/stage1-waveform.png)

### Stage 2 – Addition
- [Open Stage 2 Folder](Stage-2-Addition/)
- [Open Stage 2 README](Stage-2-Addition/README.md)
- [View Stage 2 Screenshot](Stage-2-Addition/stage2.png)
- [View Stage 2 Waveform](Stage-2-Addition/stage2-waveform.png)

### Simulation
- [Open Simulation Folder](Simulation/)
- [Open Simulation README](Simulation/README.md)
- [View Simulation Waveform](Simulation/waveform.png)

### Documentation
- [Open Documentation Folder](Documentation/)
- [Manual Calculation](Documentation/Manual-Calculation.md)
- [Cycle-by-Cycle Analysis](Documentation/Cycle-by-Cycle-Analysis.md)

## 10. Folder Structure

```text
ASSIGNMENT 2/
│
├── README.md
│
├── RTL/
│   ├── README.md
│   ├── assignment2.tlv
│   └── rtl-code.png
│
├── Stage-1-Multiplication/
│   ├── README.md
│   ├── stage1.png
│   └── stage1-waveform.png
│
├── Stage-2-Addition/
│   ├── README.md
│   ├── stage2.png
│   └── stage2-waveform.png
│
├── Simulation/
│   ├── README.md
│   └── waveform.png
│
└── Documentation/
    ├── Manual-Calculation.md
    └── Cycle-by-Cycle-Analysis.md
```

**Note:** The waveform images are optional if you do not have separate screenshots for them. Remove their links and entries from the folder structure if you do not upload those files. GitHub paths and filenames are case-sensitive.

## 11. Conclusion

For Assignment 2, I used my official roll number **25EG504H06** and selected **50406** as the five-digit Student ID for the calculations, following the assignment question.

Based on this ID, I derived the arithmetic operation, pipeline depth, and valid-control condition.

The final arithmetic expression is:

**Y = (50 × 4) + 6 = 206**

This assignment demonstrates student-ID-based parameter selection, pipelined arithmetic implementation, valid-cycle control, and simulation using TL-Verilog and Makerchip.
