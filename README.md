# LIRP — Linear Interpolation for Free42 / HP-42S

A menu-driven linear interpolation program that operates on matrix-stored lookup tables. Supports flexible column selection, automatic extrapolation detection, and loops for repeated lookups.

## Usage

Index your matrix, then run:

```
INDEX "STM"
XEQ "LIRP"
```

The soft-key menu presents two variables:

| Key | Purpose |
|-----|---------|
| `VAL` | The lookup value to interpolate at |
| `CCRR` | Column specification in `CC.RR` format (see below) |

Enter values into each via the soft keys, press `R/S` to execute. The result is displayed in R06. Press `R/S` again to return to the menu for another lookup — change one or both inputs as needed. `EXIT` to quit.

### Column Specification (`CC.RR`)

The integer part selects the **lookup column** and the fractional part (×100) selects the **result column**.

| CCRR | Meaning |
|------|---------|
| `1.03` | Look up in Column 1, return interpolated value from Column 3 |
| `2.04` | Look up in Column 2, return from Column 4 |
| `3.01` | Look up in Column 3, return from Column 1 |

Always use two-digit fractional notation — Column 2 is `.02`, not `.2`.

### Example Session

Given a 5×3 matrix `"STM"` (temperature, pressure, enthalpy):

```
INDEX "STM"
XEQ "LIRP"
  275 [VAL]   1.03 [CCRR]   R/S   →  1171.85    // enthalpy at 275°F
  1.02 [CCRR]                R/S   →  48.419     // pressure at 275°F
  325 [VAL]   1.03 [CCRR]   R/S   →  1186.75    // enthalpy at 325°F
  100 [VAL]   2.01 [CCRR]   R/S   →  324.71     // reverse: temp at pressure=100
  EXIT
```

## Extrapolation

If the lookup value falls outside the table range, the program extrapolates using the two nearest boundary rows, flashes `**EXTRAP**` on the display, and sets **Flag 00**. The result is still returned normally.

## Requirements

- The **lookup column must be sorted in ascending order**
- The matrix must have at least **2 rows**
- **Registers R00–R11** and **Flag 00** are used internally
- Default `SIZE 25` is sufficient

## Installation

Paste `LIRP.txt` into Free42 in PRGM mode, or convert and import it as a raw file. On mobile, the text listing can be pasted directly from the clipboard.

### Pasting Matrices from Spreadsheets

Create and dimension your matrix (`NEW` → `STO "name"`), then `EDITN` it. With the cursor at element `1:1`, paste tab-delimited data copied from any spreadsheet app. This works on desktop and mobile.

## Algorithm

The program scans down the lookup column in **WRAP mode**, using the row index wrapping back to 1 as the end-of-table signal — no need to query matrix dimensions. When a bracketing interval is found, it retrieves the corresponding values from the result column and applies standard linear interpolation:

```
              (V - x_low)(y_high - y_low)
  result  =  ─────────────────────────────  +  y_low
                  x_high - x_low
```

Exact matches bypass interpolation entirely.

## Resources Used

| Location | Purpose |
|----------|---------|
| `"VAL"` | Lookup value (MVAR) |
| `"CCRR"` | Column spec (MVAR) |
| R00–R05, R07–R11 | Working registers |
| R06 | Output (displayed via VIEW) |
| Flag 00 | Set on extrapolation |

## License

Public domain. Use however you like.