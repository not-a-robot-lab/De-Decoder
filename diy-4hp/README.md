# De Decoder DIY (4HP, through-hole)

The same module as the 3HP version, but easy to build yourself: only through-hole parts, and a panel you can make with just a drill.

> **Status: not built yet.** The logic was checked in software only. Order a small batch first.

![Schematic](images/schematic.png)

## Differences from the 3HP version

- 14x 2N7000 instead of 2N7002. Five of them are used as diodes.
- SMTS-102-A2 toggle switches, lever up = on
- 3 mm LEDs
- Two extra 100k resistors (R26, R27) in front of the output MOSFET, because a 2N7000 can start to conduct at a lower voltage

## Files

| File | What it is |
|---|---|
| `Schematic_De_Decoder_DIY.pdf` | Schematic |
| `Gerber_De_Decoder_DIY.zip` | Gerbers and drill file, 19.5 x 100 mm, 2 layers |
| `parts.csv` | Shopping list, 45 parts |
| `panel-drill-template.pdf` | 4HP panel at true scale with drill centres |
| `kicad/` | KiCad board (no KiCad schematic) |

## Panel

Print the template at 100% and check the 50 mm bar. Drill sizes: 6 mm for the jacks, 5 mm for the switches, 3 mm for the LEDs, 3.2 mm for the screws. Use a panel of about 2 mm thick, so the switch nuts still grip.

## Building it

![PCB](images/pcb.png)

1. Solder the resistors, capacitors and MOSFETs on the back. Cut the leads short on the front.
2. Solder the power header, also on the back.
3. Put the switches, jacks and LEDs on the front and fit the panel. Then solder them.
4. Cut the pins of switch U4 short on the back. The power plug sits just above them.

Watch out for:

- **MOSFETs:** use 2N7000, not BS170. The BS170 has its pins the other way around. Match the flat side with the drawing on the board.
- **C1:** mind the + side.
- **LEDs:** the short leg goes in the square pad.
- **Switches:** buy the -A2 type with PCB pins. Leave off the washer with the small tab, it needs an extra hole. Check one with a multimeter first: lever up should connect the middle and bottom pin.
- **Power header:** pins 1 and 2 (the square pad end) are +12 V, 3 to 8 are ground, 9 and 10 (-12 V) are not connected. Check this against your own cable.
