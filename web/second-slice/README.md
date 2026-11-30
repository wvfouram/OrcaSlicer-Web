# Second Slice

A single `second-slice.html` file: OrcaSlicer 2.5.1's engine compiled to WebAssembly, with an Orca-style interface.
Double-click it to open it in Chrome or Edge. No server or install is needed.

## Printers
Every Bambu Lab printer, each with its 0.2, 0.4, 0.6 and 0.8 mm nozzles:
X1 Carbon, X1, X1E, P1S, P1P, P2S, A1, A1 mini, A2L, H2D, H2D Pro, H2S, H2C, X2D.
Picking a printer loads its machine settings and its default "Standard" process from `resources/profiles/BBL`,
and switches the bed to that printer's size and plate model. Filaments and colours are kept.

## Export
**Export plate sliced file** saves a `.gcode.3mf`. The engine's file is finished with the chosen printer's model id,
the slicer version, and each filament's type, colour and filament id, so Bambu printers and Bambu Handy accept it.

## Rebuilding the printer data
`tools/gen_printers.py` builds the `BAMBU_PRINTERS` block from this repo's Bambu profiles.
