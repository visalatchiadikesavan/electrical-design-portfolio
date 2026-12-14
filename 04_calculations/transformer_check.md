# Transformer Check

| Item | Calculation | Result |
|---|---|---|
| Building maximum demand | from load_list.xlsx | 150.24 kW |
| EV chargers | 3 x 22 kW | 66 kW |
| Total maximum demand | 150.24 + 66 | 216.24 kW |
| Apparent power | 216.24 / 0.95 | 227.6 kVA |
| Transformer loading | 227.6 / 250 | 91% |

## Current on the 400 V side
- Design current: 227,600 / (1.73 x 400) = about 329 A
- Transformer rated current: 250,000 / (1.73 x 400) = about 361 A

## Result
The 250 kVA transformer is sufficient, with about 9% spare capacity.
PV output is not counted (no output at night).
EV load management protects against overload.
