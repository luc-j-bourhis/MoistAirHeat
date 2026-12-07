# Sensible and latent heat of saturated moist air

A rough calculation of the heat content of 1 m³ of saturated moist air at 20 °C and 1 atm.
Following the psychrometric (ASHRAE) convention, it is measured relative to dry air and liquid water at 0 °C.

| Per m³ | Value |
|---|---|
| Sensible heat of the water vapour | 0.659 kJ |
| Sensible heat of the dry air | 23.7 kJ |
| Latent heat of the water vapour | 43.3 kJ |
| **Total** | **67.6 kJ** |

Air and water vapour are treated as ideal gases and the enhancement factor is neglected.
The results are accurate to about 0.5 %.

## Files

- `MoistAirHeat.tex` / `MoistAirHeat.pdf`: the note, with the equations, the input values and their
  sources (IAPWS-95 via the NIST WebBook, Lemmon et al. 2000 for air, CIPM-2007, CODATA 2018), and
  the numerical evaluation.
- `MoistAirHeat.nb`: a Wolfram notebook that reproduces the numerical evaluation, using the same
  variable names as the note.

Build the PDF with `latexmk -pdf MoistAirHeat.tex`.
