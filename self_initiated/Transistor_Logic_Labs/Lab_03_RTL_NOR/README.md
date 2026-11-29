# Lab 03 — RTL BJT NOR Gate

A two-input NOR gate implemented using two NPN transistors in a parallel switching arrangement, using Resistor-Transistor Logic (RTL).

## Circuit Configuration
- 2 × NPN transistors
- 1 × 1 kΩ collector pull-up resistor
- 2 × 10 kΩ base resistors
- 5 V supply
- Output measured at the collector/output node relative to ground

## Circuit Arrangement
- 5 V supply → 1 kΩ pull-up resistor → output node
- Both transistor collectors connect to the output node
- Both transistor emitters connect to ground
- Input A passes through a 10 kΩ resistor to Q1 base
- Input B passes through a 10 kΩ resistor to Q2 base
- Transistors are connected in parallel

## Verified Measurements

| Input A | Input B | Output voltage | Logic state |
|---|---|---:|---|
| 0 V | 0 V | 5 V | HIGH (1) |
| 0 V | 5 V | 70.053 mV | LOW (0) |
| 5 V | 0 V | 70.053 mV | LOW (0) |
| 5 V | 5 V | 54.147 mV | LOW (0) |

## Truth Table

| A | B | NOR Output |
|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

The measurements match the NOR truth table: only the 0,0 input combination produces a HIGH output.

## Status
- [x] Circuit simulation and all four truth-table states verified
- [ ] Report PDF uploaded
- [ ] Circuit screenshot uploaded
- [ ] Falstad text export uploaded
- [ ] Measurement screenshot uploaded

## Evidence Files
- `Lab_03_Report.pdf` — lab report
- `Lab_03_Circuit.png` — circuit screenshot
- `Lab_03_RTL_NOR.txt` — Falstad circuit text export
- `Measurements.png` — measurement evidence
