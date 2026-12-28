# Build guide

The De Decoder is a kit to learn SMD soldering. It has 32 SMD parts, but only two kinds of package that matter: 0805 (resistors) and SOT-23 (the MOSFET, 14 times the same one).

All parts are in [`parts.csv`](parts.csv).

![Placement map](images/placement.png)

## What you need

- Soldering iron with a small chisel tip, around 330 to 350 °C
- Thin solder, 0.5 mm or thinner
- Pointed tweezers
- Multimeter
- Good light, and a magnifier if you like

## How to solder an SMD part

1. Put a little solder on **one** pad.
2. Hold the part with tweezers. Melt the solder on that pad and slide the part into place.
3. Check that it is straight and flat. If not, melt the pad again and move it.
4. Solder the other pad or pads.
5. Go back to the first pad and add a bit of fresh solder.

A good joint is shiny and curves up from the pad to the part. Too much solder? Clean the tip and touch the joint again: the tip takes some of the solder with it.

## Step 1: SMD parts (back)

Take one value out of its bag at a time, so nothing gets mixed up.

1. **Resistors.** Start here, they are the easiest. They can go either way round. Read the number on top: 103 or 1002 is 10k, 472 or 4701 is 4.7k, 104 or 1003 is 100k, 102 or 1001 is 1k.
2. **Capacitors C1 and C2.** They have no marking and can go either way round. C1 is the largest one.
3. **MOSFETs.** The three legs fit only one way. Touch something grounded first, because static electricity can damage them.

Check every joint. A MOSFET has one leg on one side and two legs on the other side. Make sure there is no solder between those two legs.

Do you measure a connection between them on Q26, Q27, Q28, Q29 or Q30? That is normal: the board already connects them there. You don't have to do anything.

## Step 2: power header (back)

Put the header on the back and solder it on the front. Do this **before** the switches and the Q jack, because they sit right next to these joints.

## Aluminium panel: draw your own labels (optional)

The laser-cut panel has its labels already. The aluminium panel is bare metal, so you can draw them yourself with a permanent marker, such as a Sharpie. Do this before step 3, while the panel is still loose.

1. Hold the panel with the bare metal side towards you and the four small LED slots on the left.
2. Sand it lightly in one direction with fine paper. This gives a brushed look and hides scratches.
3. Wipe it clean with alcohol and let it dry.
4. Draw the labels to the right of the holes, from top to bottom:

| Next to | Label |
|---|---|
| Top jack | A |
| Second jack | B |
| Switch 1 | 00 |
| Switch 2 | 10 |
| Switch 3 | 01 |
| Switch 4 | 11 |
| Bottom jack | Q |

Made a mistake? Wipe it off with alcohol and draw it again.

Marker rubs off bare metal over time. Thin layers of clear spray protect it. Test the spray first on a spare panel or a piece of scrap metal, because some sprays make the ink run.

## Step 3: switches, jacks and LEDs (front)

1. Put the switches, jacks and LEDs in the board. Do not solder them yet.
2. **LEDs:** the short leg goes in the square pad.
3. Fit the panel and put the nuts on the jacks.
4. Push the LEDs into their slots until they are level with the panel.
5. Check that all levers move freely. Then solder everything on the back.

## Step 4: check before you connect power

- Measure between +12 V (the square pad of the power header) and ground, with the red lead on +12 V. The meter should not beep.
- Check your power cable. On this board, pins 1 and 2 (the end with the square pad, marked +12V) are +12 V, 3 to 8 are ground, 9 and 10 are not connected.

If you plug the cable in the wrong way round, the module does not work, but Q26 protects it.

## Step 5: test

Connect power with nothing in the jacks. LED1 should light up. Then use gates (5 V or more) on A and B:

| A | B | LED that lights up |
|---|---|---|
| low | low | LED1 (00) |
| high | low | LED2 (10) |
| low | high | LED3 (01) |
| high | high | LED4 (11) |

Move the switch next to the LED that is on up. LED5 lights up and Q goes high, to about 10 or 11 V. Move the switch down and Q goes back to 0 V.

## If something does not work

First look at the joints with a magnifier and heat the doubtful ones again with a bit of fresh solder. That solves most problems.

| What you see | Where to look |
|---|---|
| Nothing lights up | Power cable, power header, Q26 |
| One LED never lights up | That LED (short leg in the square pad?), its resistor and its MOSFET: R11 and Q1 for LED1, R16 and Q4 for LED2, R17 and Q6 for LED3, R18 and Q8 for LED4 |
| LED1 and LED2 do not work | Q2, Q10, R7 |
| LED3 and LED4 do not work | Q5, R8, R25 |
| LED1 and LED3 do not work | Q9, R6 |
| LED2 and LED4 do not work | R5, R24 |
| One switch does nothing | That switch and its MOSFET: Q29 for 00, Q30 for 10, Q28 for 01, Q27 for 11 |
| LED5 works, but Q does not | Q22, R20, R21, R26, R27 |
| Q works, but LED5 does not | LED5, R22 |

Voltages to measure, with the black lead on ground:

| Where | Q high | Q low |
|---|---|---|
| + (C1) | about 11.3 V | about 11.3 V |
| Bus (the leg of R19 that is not +) | about 0.7 V | about 10.8 V |
| Gate of Q22 | about 0.35 V | about 5.4 V |

These voltages come from a simulation, so yours can differ a little.
