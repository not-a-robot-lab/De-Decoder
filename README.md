# De Decoder

An SMD soldering starter kit for Eurorack: a discrete programmable logic gate, where 4 switches set the truth table. The only transistor used is the 2N7002, 14 times, also in place of the diodes.

New to SMD? It is easier than through-hole. Start with the [build guide](BUILD.md).

> **Status:** rev 1.0 was built and tested, and it works. **Rev 1.1 has not been built yet.** The logic was checked in software only.

![Schematic](images/schematic.png)

!([Simulation](https://www.falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIiSeATAVQOx0DM2AHFQGwCcndqIARoiLZUAB0EIALI1QA3CBSqoAtpiEBTALRIUAPgBQUKMABKUAB6IqLFlEm3rtxktg5UAd3gIRUZQENzWUUEAHoDI2BoSwRHOwcbKB0XLx8FGJoRMMNjABkAUQARCysEpKhYpHYfLxdlAHtEABN1GD8AVwAbNE0O9Ua+NJQoEABzN2GJH2V+cm98FCyI92KY0qryhKoidlQU0PDjDBWK9cZGdkSq3fHRCn3s4EaVxhZJS+woM4vK6qsVBoQzVanTQ9yWz1e70+kJoLGu3jBxjM0Uk9jidjRznhPk8438gWCi2MUUQqNsaLJiSQyXGaSoGURwHyRRRaLKlJ+8NqAKB7S6AzuwzGCImeJmOHmjOWrNsPwxDm22MZRxlUMknG+V1cItuCKJjxWRFRao17y5-yaLT5oP10qExrlRresKV+uRiCq5Nsns+NJFuJF+KCyCU+pJCB9aJ9SSVUDpDP1zJW0epUGjWpqFsBVpBAuQfGFPgEYtmeGwCwOwDtEdYUJ9Wx22sylZVHtrcvY2zNTbEbn1T2idGwbw7Xc52u5luB-NtKyHI-W8-KrFdlfdCDo7C9UE3Tj9OL2vgCwepjPDu-RF5jPbjVgTlaTg63VKoO+f48zvh5Of5w0GBfGYtA3FOZyylOd30XZ8G1XB5Ww3SCPhYSpu0PXUKweAdEBYdgFyQlCPz+L8p2tcDohwvCoAo5c4R7WdoheZ1aydGjYPBaIWNhHdh1YujK2rJcuOol0+IeathNrThrF4vY3RWKTZVTBSoA1WMAymY9CUrcNlLKZSRMPQZCGbMT5OkrjuFfAy+zXeSpPRSzfTUw8gy0h4dPstFHOvQy7wIRlH0QbylPs6yYizXlcz-QVRkAyYVBAssMIiDyrPbbAuzC1IKGMkyUpWShMvSzK6H3VAjOMxkRgKjKLnoV9Crqmw2OMGAaqKxSeKyiKfxtWzoh0HiykGt5VJvdSVE0kMzwKygR1TEbEik2MKv8-VqoGubyioeausVUT8s2ob7J0d9lpvVbGTa6Ido+eqNgcUrY3qEiQU0AA7OpGjAL71CulZJAIcpSvlYGyuI7Npz6h5rqEdZ7vrJ6bxeyHSP1WGNxoMG30e8GUcimdKwx5wPkYIhX3OJxyee78oaq55n0pz5GdeFqq2OTZOb3X49X4gG0ViSkSbZ6tYhJ5nuZFhnudB4WDuMasmfFpXzjZjHcNJ8m0wSMm8dptHKw2j0defLcnFZ+X2eiesEh9OXZL5p94lsC97Zs0zrdrcWzd9Hm8oV5Mdax12aCl62g4+H2vjZnSLkkAjjXjxtfOQSqwwKxOE7eew-fKnK08NjPs5YD4kETsaHZhou7AIzzKhp17CYedckHsr4lop0PxpcqbT3Tga2-ODu7H8i787WwuB9faQGs8+ww4oTygdukfc-oqxAdX8pN-qheYk3wGPm2D5D734+t-P3fLerMvs6z6FJD32+H63xi98Pl+P6vyv2NJIHGJ3FjN+185xAMhKVO6SMf7EnkhcFiz8nQrXHv7SI1d4HGk9Eg1OBcHhG2QBg9sGCdpqzQQ6eyiDkb61zHJKedhcLDzJM5PEvdQzaQKp5ehrdXzk1oinSghB6a0PPlwqARBNxP3IdJcWPC97SKkUA6mICBrGnQW8Igp4lEUBUamDWoiNHQKth6Te6jXy6N1mzcwHNZQXGYLKTgsYMBgAoLRNA6gcAoMsaqFCkgzoOKccgFxbjU6Mk8W2axaZpKtz8c41AricDJWMKEhC4S6A4SWtEgJsSgk6BCbNTcS1vitxHNwDJxD0BBIAIoBVgTXC4ppzE3l1CgnINSWL0JzrGJp9xgAhHABAAwQA))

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
| `BUILD.md` | Build guide |
| `parts.csv` | Complete parts list for the kit |
| `kicad/` | KiCad board (no KiCad schematic) |
| `assembly/` | Everything to order it: Gerbers with drill file, BOM and placement file for the SMD parts (all on the back) |
| `panel/` | Laser-cut panel: cutting file (SVG) and drawing at true scale (PDF). Optional: Gerber for a bare aluminium version without labels (1 layer, 1.6 mm). It is mirrored: the bare metal back of the board is the front of the panel |
| `rev-1.0/` | The old, tested version |

## Building it

![PCB](images/pcb.png)

The [build guide](BUILD.md) has the placement map, the solder order, a test and help if something does not work.

**Power header:** pins 1 and 2 (the square pad end) are +12 V, 3 to 8 are ground, 9 and 10 (-12 V) are not connected. Check this against your own cable.

**Check before ordering:** print the panel PDF at 100% and lay your own parts on it. The switch slots in the panel are made for a lever of 3.9 mm that moves 2.2 mm. The panel and the switch footprint are not tested with real parts yet. When you have the parts placed for you, check the rotation of the MOSFETs in the preview.
