# Simulation – Assignment 2

## 1. Overview

This folder contains the simulation evidence for Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog.

The design uses two pipeline stages:
- Stage 1: Multiply A by B.
- Stage 2: Add C to the multiplication result.

The expected arithmetic result for the assigned values is **206**.

## 2. Student-ID-Based Values

- Full college roll number: `25EG504H06`
- Five-digit assignment ID used: `50406`
- A = 50
- B = 4
- C = 6
- D = 15 (sum of the five digits; not used in this selected operation)

The assignment ID `50406` is the five-digit value used for the assignment calculations, taken from the full college roll number as used in this report.

## 3. Expected Calculation

The last digit of the assignment ID is 6, so the selected operation is:

`Y = (A × B) + C`

Substituting the values:

`Y = (50 × 4) + 6`

`Y = 200 + 6 = 206`

Expected values:
- Product = 200 decimal = `16'h00C8`
- Final result = 206 decimal = `16'h00CE`

## 4. Pipeline and Valid Control

The second-last digit is 0, selecting a two-stage pipeline.

- **Stage 1 (`@1`):** calculates `$product = $A * $B`.
- **Stage 2 (`@2`):** calculates `$result = $product + $C`.

The first digit is 5, selecting alternate-cycle valid control. The input-valid signal is intended to alternate between accepted and not-accepted cycles. Check the actual waveform to confirm the precise cycle alignment and propagation of valid signals.

## 5. Waveform Screenshot

Save the actual Makerchip waveform screenshot in this folder using the filename `waveform.png`.

The waveform should show, where available:
- `A`, `B`, and `C`
- `product`
- `result`
- `valid_in`
- `valid_stage1`
- `valid_out`

Insert the screenshot below:

![Simulation waveform](waveform.png)

## 6. Simulation Result

The expected arithmetic values are:
- `product = 200` (`00C8`)
- `result = 206` (`00CE`)

Use the actual Makerchip simulation output and waveform as evidence. A message such as “Simulation PASSED” indicates that the simulation completed according to its pass condition; it should be considered together with the waveform and the design's result-checking signal.

## 7. Conclusion

The simulation is used to inspect the two-stage arithmetic pipeline, verify the intermediate multiplication value, check the final addition result, and observe the alternate-cycle valid signals. The expected final arithmetic result for assignment ID `50406` is **206 (`16'h00CE`)**.
