# Lab 02 — RTL BJT NAND Gate

- `Lab_02_Report.pdf` — lab report
- `Lab_02_Circuit.png` — circuit screenshot
- `Lab_02_RTL_NAND.txt` — Falstad circuit text export
- `Measurements.png` — measurement evidence

## Status
- [x] Circuit simulation and all four truth-table states verified
- [ ] Report PDF uploaded
- [ ] Circuit screenshot uploaded
- [ ] Falstad text export uploaded
- [ ] Measurement screenshot uploaded

## Verified measurements

| Input A | Input B | Output voltage | Logic state |
|---|---|---:|---|
| 0 V | 0 V | 5 V | HIGH (1) |
| 0 V | 5 V | 5 V | HIGH (1) |
| 5 V | 0 V | 5 V | HIGH (1) |
| 5 V | 5 V | 141.946 mV | LOW (0) |

The measured outputs match the two-input NAND truth table.
