# Stage 1 – Multiplication

## 1. Overview

This folder documents **Stage 1 (Multiplication)** of Assignment 2. The design uses TL-Verilog in the Makerchip IDE and is based on the five-digit Student ID `50406`, taken from my full college roll number `25EG504H06` as per the assignment question.

In this pipeline stage, the design multiplies input values A and B and stores the product for use by Stage 2.

## 2. Student ID-Based Inputs

| Parameter | Derivation | Value |
|---|---|---:|
| Full Roll Number | College roll number | 25EG504H06 |
| Student ID Used | Five-digit ID selected for assignment | 50406 |
| A | First two digits | 50 |
| B | Middle digit | 4 |
| C | Last two digits | 06 = 6 |

## 3. Stage 1 Operation

The arithmetic operation selected for Student ID `50406` is:

\[
Y = (A \times B) + C
\]

Stage 1 performs only the multiplication:

\[
Product = A \times B
\]

Substituting the values:

\[
Product = 50 \times 4 = 200
\]

**Stage 1 output: 200 (decimal) = 16'h00C8 (16-bit hexadecimal).**

## 4. TL-Verilog Code

The Stage 1 logic in `assignment2.tlv` is:

```tlv
@1
   // Stage 1: Multiplication
   $product[15:0] = $A * $B;
   $valid_stage1 = $valid_in;
```

## 5. Code Explanation

- `@1` identifies pipeline stage 1.
- `$product[15:0]` defines a 16-bit product signal.
- `$A * $B` multiplies the two input values.
- `$valid_stage1 = $valid_in` carries the input-valid indication along with the multiplication result to the next stage.

For the selected inputs:

| Signal | Value |
|---|---:|
| A | 50 |
| B | 4 |
| Product | **200** |
| Product (Hex) | **00C8** |

## 6. Stage 1 Screenshot

Save your Makerchip screenshot for the multiplication stage in this folder with the exact filename `stage1.png`.

Add the following Markdown to display it:

```markdown
![Stage 1 – Multiplication](stage1.png)
```

The image should show the Stage 1 multiplication code or the relevant pipeline waveform.

## 7. Connection to Stage 2

The product generated in Stage 1 is used by Stage 2.

Stage 2 performs:

\[
Y = Product + C
\]

\[
Y = 200 + 6 = 206
\]

The valid signal is also passed forward so that the final result can be interpreted only when the corresponding output-valid signal is asserted.

## 8. Conclusion

Stage 1 performs the multiplication of A and B for Student ID `50406`.

\[
50 \times 4 = 200
\]

The resulting 16-bit product (`00C8` hexadecimal) is passed to Stage 2 for the final addition.
