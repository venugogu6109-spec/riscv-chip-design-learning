# Manual Calculation – Assignment 2

## 1. Purpose

This document explains the manual calculation for **Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog**. It shows how the assignment ID determines the input values, arithmetic operation, pipeline depth, valid-control pattern, and expected output.

> **Important:** The full college roll number is `25EG504H06`. The five-digit assignment ID used for the calculations in this report is `50406`.

## 2. Deriving the Inputs from the Assignment ID

Assignment ID:

`50406`

Write the digits separately:

| Position | Digit |
|---|---:|
| First digit | 5 |
| Second digit | 0 |
| Middle digit | 4 |
| Fourth digit | 0 |
| Last digit | 6 |

According to the assignment's input rule:

- **A** = first two digits = `50`
- **B** = middle digit = `4`
- **C** = last two digits = `06` = `6`
- **D** = sum of all five digits = `5 + 0 + 4 + 0 + 6 = 15`

Therefore:

| Input | Value |
|---|---:|
| A | 50 |
| B | 4 |
| C | 6 |
| D | 15 |

`D = 15` is derived for completeness. It is not used in the operation selected for this ID.

## 3. Selecting the Arithmetic Operation

The last digit of the assignment ID is `6`.

According to the assignment's operation rule, a last digit of 6 or 7 selects:

`Y = (A × B) + C`

Substitute the derived values:

`Y = (50 × 4) + 6`

First perform the multiplication:

`50 × 4 = 200`

Then add C:

`200 + 6 = 206`

Therefore, the expected final result is:

**Y = 206 (decimal)**

## 4. Selecting the Pipeline Depth

The second-last digit of `50406` is `0`.

According to the assignment's pipeline-depth rule, digits 0, 1, or 2 select a **two-stage pipeline**.

The operation is divided into these stages:

| Stage | Operation | Expected value |
|---|---|---:|
| Stage 1 | `product = A × B` | `50 × 4 = 200` |
| Stage 2 | `result = product + C` | `200 + 6 = 206` |

### Pipeline flow

```text
Inputs
 A = 50, B = 4, C = 6
          |
          v
+------------------------+
| Stage 1: Multiplication|
| product = A × B        |
| product = 50 × 4 = 200 |
+------------------------+
          |
          v
+------------------------+
| Stage 2: Addition      |
| result = product + C   |
| result = 200 + 6 = 206 |
+------------------------+
          |
          v
 Final result = 206
```

## 5. Selecting the Valid-Control Pattern

The first digit of the assignment ID is `5`.

According to the assignment's valid-control rule, digits 3, 4, or 5 select **alternate-cycle acceptance**.

The intended pattern alternates between an accepted cycle (`1`) and a non-accepted cycle (`0`):

| Cycle sequence | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Valid pattern | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |

The exact first accepted cycle and signal timing must be checked in the Makerchip waveform because reset and counter initialization affect the observed alignment.

## 6. Decimal-to-Hexadecimal Conversion

The RTL uses a 16-bit result. Convert the expected intermediate and final values to hexadecimal.

### Intermediate product: 200 decimal

`200 ÷ 16 = 12 remainder 8`

- 12 in hexadecimal is `C`.
- 8 in hexadecimal is `8`.

Therefore:

`200 decimal = 00C8 hexadecimal`

### Final result: 206 decimal

`206 ÷ 16 = 12 remainder 14`

- 12 in hexadecimal is `C`.
- 14 in hexadecimal is `E`.

Therefore:

`206 decimal = 00CE hexadecimal`

| Signal | Decimal | 16-bit hexadecimal |
|---|---:|---|
| A | 50 | `0032` |
| B | 4 | `0004` |
| C | 6 | `0006` |
| Product | 200 | `00C8` |
| Final result | 206 | `00CE` |

## 7. Connection to the TL-Verilog Design

The following code fragments show how the manual calculation maps to the two pipeline stages.

### Stage 1 – Multiplication

```tlv
@1
   $product[15:0] = $A * $B;
   $valid_stage1 = $valid_in;
```

Manual calculation:

`$product = 50 × 4 = 200 = 16'h00C8`

Stage 1 produces the intermediate product and carries the valid signal forward.

Screenshot: `../Stage-1-Multiplication/stage1.png`

![Stage 1 multiplication code](../Stage-1-Multiplication/stage1.png)

### Stage 2 – Addition

```tlv
@2
   $result[15:0] = $product + $C;
   $valid_out = $valid_stage1;
```

Manual calculation:

`$result = 200 + 6 = 206 = 16'h00CE`

Stage 2 adds C to the product and carries the valid signal to the output.

Screenshot: `../Stage-2-Addition/stage2.png`

![Stage 2 addition code](../Stage-2-Addition/stage2.png)

### Complete RTL screenshot

Screenshot: `../RTL/rtl-code.png`

![Complete TL-Verilog RTL code](../RTL/rtl-code.png)

## 8. Simulation Evidence

The Makerchip waveform should be used to check the actual signal values and valid-signal timing.

Expected arithmetic values:

- `A = 50`
- `B = 4`
- `C = 6`
- `product = 200` (`16'h00C8`)
- `result = 206` (`16'h00CE`)

Screenshot: `../Simulation/waveform.png`

![Makerchip simulation waveform](../Simulation/waveform.png)

If an image does not appear on GitHub, check that the screenshot exists at the exact relative path and that its filename and capitalization match.

## 9. Final Manual Verification

| Check | Expected value |
|---|---|
| Assignment ID used | `50406` |
| Full college roll number | `25EG504H06` |
| A | 50 |
| B | 4 |
| C | 6 |
| D | 15 |
| Selected operation | `(A × B) + C` |
| Pipeline depth | 2 stages |
| Valid-control | Alternate cycles |
| Stage 1 product | 200 (`00C8`) |
| Final result | 206 (`00CE`) |

## 10. Conclusion

For assignment ID `50406`, the selected arithmetic operation is `(A × B) + C`. The derived inputs are A = 50, B = 4, and C = 6. The operation is implemented using a two-stage pipeline: Stage 1 calculates the multiplication result of 200, and Stage 2 adds 6 to produce the final result of **206 (`16'h00CE`)**. The first digit selects alternate-cycle valid control.

The screenshots linked above should be replaced or supplied with genuine screenshots captured from the user's Makerchip design and simulation.
