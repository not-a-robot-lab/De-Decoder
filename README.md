# De Decoder

A discrete programmable logic gate for Eurorack, where 4 switches set the truth table. The only transistor used is the 2N7002, also in place of the diodes.

> **Status:** rev 1.0 was built and tested, and it works. **Rev 1.1 and the DIY version have not been built yet.** Their logic was checked in software only.

## Two versions

| Version | Size | Parts | Where |
|---|---|---|---|
| SMD | 3HP | 2N7002 or BSS138, can be assembled by JLCPCB | this page |
| DIY | 4HP | 2N7000, all through-hole, drillable panel | [`diy-4hp/`](diy-4hp/) |

![Schematic](images/schematic.png)

## How it works

Inputs A and B select one of four rows. Each row has an LED and a switch. When the selected row's switch is on, output Q goes high.

| Switch | On when A B = |
|---|---|
| 00 | A low, B low |
| 10 | A high, B low |
| 01 | A low, B high |
| 11 | A high, B high |

Together the switches give all 16 two-input functions. For example:

| Function | 00 | 10 | 01 | 11 |
|---|---|---|---|---|
| AND | off | off | off | **on** |
| OR | off | **on** | **on** | **on** |
| XOR | off | **on** | **on** | off |
| NAND | **on** | **on** | **on** | off |
| NOR | **on** | off | off | off |
| XNOR | **on** | off | off | **on** |

The columns are the four switches, from top to bottom on the panel.

## What changed in rev 1.1

- 14 MOSFETs instead of 30, and 16 resistors instead of 23
- The decoder rows and the bus are now active low, so the LEDs hang directly on the rows
- 100k pull-downs on the inputs instead of MOSFET clamps, so an unpatched input reads low
- Two 100k resistors (R26, R27) at the gate of the output MOSFET, so the circuit depends less on the exact MOSFET. Both 2N7002 and BSS138 can be used, also mixed.
- Fits 3HP

## Specs

- 3HP, PCB 14.5 x 100 mm, 2 layers
- +12 V only, reverse polarity protected
- Q is about 11 V when high

## Files

| File | What it is |
|---|---|
| `Schematic_De_Decoder.pdf` | Schematic |
| `Gerber_De_Decoder.zip` | Gerbers and drill file |
| `kicad/` | KiCad board (no KiCad schematic) |
| `assembly/` | BOM and placement file for the SMD parts, all on the back |
| `panel/` | Panel drawing at true scale (PDF) and laser cutting file (SVG) |
| `diy-4hp/` | The through-hole version, with its own files and build notes |
| `rev-1.0/` | The old, tested version |

## Building it

![PCB](images/pcb.png)

Parts to solder by hand:

- 3x PJ398SM jack (Thonkiconn)
- 4x SS12D10 slide switch, G7 lever
- 5x LED 2x5x7 mm
- 1x 2x5 pin header, 2.54 mm

Solder the SMD parts first, then the power header. It sits on the back and its joints are on the front, between the last switch and the Q jack. Then the switches, jacks and LEDs.

**Power header:** pins 1 and 2 (the square pad end) are +12 V, 3 to 8 are ground, 9 and 10 (-12 V) are not connected. Check this against your own cable.

**Check before ordering:** print the panel PDF at 100% and lay your own parts on it. The switch footprint and the switch slots in the panel are not verified with real parts yet. When JLCPCB places the parts, check the rotation of the MOSFETs in the preview.
