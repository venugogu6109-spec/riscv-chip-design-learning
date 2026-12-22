# Cycle-by-Cycle Analysis – Assignment 2

## 1. Purpose

This document explains how the two-stage TL-Verilog arithmetic pipeline is expected to process inputs over clock cycles, and how the valid signals indicate whether a result is accepted.

**Important:** This is a conceptual cycle-by-cycle guide based on the assignment configuration and RTL structure. The exact cycle numbers and signal alignment must be confirmed using the actual Makerchip waveform.

## 2. Design Configuration

| Parameter | Value |
|---|---|
| Full college roll number | `25EG504H06` |
| Five-digit assignment ID used | `50406` |
| A | 50 |
| B | 4 |
| C | 6 |
| D | 15 |
| Arithmetic operation | `(A × B) + C` |
| Pipeline depth | 2 stages |
| Valid-control mode | Alternate cycles |
| Expected product | 200 (`16'h00C8`) |
| Expected result | 206 (`16'h00CE`) |

## 3. Pipeline Stages

### Stage 1 – Multiplication (`@1`)

```tlv
@1
   $product[15:0] = $A * $B;
   $valid_stage1 = $valid_in;
```

This stage multiplies A and B:

`product = 50 × 4 = 200`

Expected product:

- Decimal: `200`
- 16-bit hexadecimal: `00C8`

The valid signal is passed from the input to the Stage 1 valid signal.

### Stage 2 – Addition (`@2`)

```tlv
@2
   $result[15:0] = $product + $C;
   $valid_out = $valid_stage1;
```

This stage adds C to the product:

`result = 200 + 6 = 206`

Expected result:

- Decimal: `206`
- 16-bit hexadecimal: `00CE`

The valid signal is passed from Stage 1 to the output valid signal.

## 4. Alternate-Cycle Valid Pattern

The first digit of assignment ID `50406` is 5. The assignment rule selects alternate-cycle acceptance.

The intended input-valid pattern is:

| Cycle sequence | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `valid_in` pattern | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |

- `1` means an input is marked valid.
- `0` means the input is not marked valid.

The exact first accepted cycle depends on reset and counter initialization. In the supplied RTL, valid control is derived from the cycle-counter least-significant bit, so use the waveform to confirm the phase.

## 5. Conceptual Cycle-by-Cycle View

The table below illustrates the intended flow for a continuously available set of constant inputs. It is not a measured waveform or a guarantee of absolute cycle numbers.

| Cycle slot | Input valid | Stage 1 activity | Stage 2 activity |
|---|---:|---|---|
| 1 | 1 | Multiply `50 × 4`; product = 200 | No earlier valid item shown in this illustration |
| 2 | 0 | Input not valid | Process the preceding valid product and add 6; result = 206 |
| 3 | 1 | Multiply `50 × 4`; product = 200 | No valid item from the immediately preceding invalid input |
| 4 | 0 | Input not valid | Process the preceding valid product and add 6; result = 206 |
| 5 | 1 | Multiply `50 × 4`; product = 200 | No valid item from the immediately preceding invalid input |
| 6 | 0 | Input not valid | Process the preceding valid product and add 6; result = 206 |

**Timing note:** TL-Verilog pipeline stages and cycle-counter/reset behavior determine the actual waveform alignment. Confirm whether the result and `valid_out` appear in the same displayed cycle in Makerchip before recording exact cycle numbers in a report.

## 6. Valid-Signal Propagation

The RTL includes these assignments:

```tlv
// Input valid control
$valid_in = !$reset && !(*cyc_cnt[0]);

// Stage 1 valid
$valid_stage1 = $valid_in;

// Stage 2 valid
$valid_out = $valid_stage1;
```

The intended control flow is:

```text
valid_in
   |
   v
valid_stage1
   |
   v
valid_out
```

Check the waveform to verify the actual stage-to-stage timing. Do not assume that all three signals have identical timing simply because they are connected by assignments in different pipeline stages.

## 7. Expected Waveform Signals

Capture a genuine Makerchip waveform containing as many of these signals as possible:

- `reset`
- `cyc_cnt`
- `A`, `B`, `C`
- `valid_in`
- `product`
- `valid_stage1`
- `result`
- `valid_out`
- `failed`
- `passed`

Expected arithmetic values:

| Signal | Expected value |
|---|---:|
| A | 50 (`0032`) |
| B | 4 (`0004`) |
| C | 6 (`0006`) |
| product | 200 (`00C8`) |
| result | 206 (`00CE`) |

Save the actual screenshot as:

`../Simulation/waveform.png`

![Cycle-by-cycle simulation waveform](../Simulation/waveform.png)

## 8. How to Verify the Simulation

1. Open the assignment design in Makerchip.
2. Run the simulation.
3. Open the waveform view.
4. Locate `valid_in`, `valid_stage1`, and `valid_out`.
5. Check the alternating valid pattern and how it propagates through the stages.
6. When a valid result is produced, check that `product` is 200 and `result` is 206.
7. Check the `failed` signal and simulation status.
8. Record the actual cycle numbers from the waveform if your report requires exact timing.

A `Simulation PASSED` message should be considered together with the waveform and the design's result-checking signal. In the supplied code, the pass indicator is also tied to a cycle-count threshold, so that message alone does not prove every result was checked.

## 9. Conclusion

The design uses a two-stage pipeline for `(A × B) + C`. Stage 1 calculates `50 × 4 = 200`, and Stage 2 calculates `200 + 6 = 206`. The assignment selects alternate-cycle valid control. The Makerchip waveform is the evidence for the actual cycle alignment, valid-signal propagation, and final output.

**Expected final arithmetic result: 206 decimal (`16'h00CE`).**
