# c3te

![c3te pcb front](assets/pcb-front.png)

hi! this is c3te, a hello kitty inspired pcb keychain.

the idea started with wanting to make a compact custom keychain pcb with animated lighting in the bow and cheeks, plus a built-in nfc tag antenna on the board itself.

this repository contains the pcb renders, layout, schematic, 3d step file, and gerbers for manufacturing.

## so, what does it do?

the keychain packs a microcontroller, lighting controls, power, and nfc into a custom shaped pcb:

- **soic-8 microcontroller (attiny85):** handles the led patterns and button mode switching
- **5 through-hole smd leds:** reverse-mounted leds arranged for the bow (`bow_sides`, `bow_center`) and cheeks (`cheeks`) so the light shines cleanly through the front
- **push button (`sw2`):** toggles between different light modes in the bow and the cheeks
- **power switch (`sw1`):** slide switch to turn the keychain on or off
- **coin cell battery (`bt1`):** cr1632 (`gt-cr1632-1au` holder) powering the board from the back side
- **6 resistors & 3 capacitors:** current limiting, pull-ups, and power decoupling
- **13.56 mhz nfc chip (`u2`):** connected to a spiral pcb trace antenna in the ear

## hardware & pcb

![c3te pcb back](assets/pcb-back.png)

all active components, the coin cell holder, the slide switch, the mode button, and the nfc coil are mounted on the back so the front silkscreen stays clean and minimal with only the hello kitty outline and light cutouts.

![c3te pcb layout](assets/pcb-layout.png)

pressing the tactile button (`sw2`) cycles through lighting modes across the bow and cheeks, and the slide switch (`sw1`) cuts battery power completely when not in use.

## schematic

![c3te schematic](assets/schematic.png)

you can also download the full vector schematic pdf here:
- [schematic pdf](schematic/schematic.pdf)

## 3d model

you can inspect or import the 3d pcb model into cad tools using the step file:
- [3d pcb step file](3d/3d_pcb.step)

## gerbers

ready-to-manufacture pcb fabrication files are stored separately in the gerbers folder:
- [gerbers zip](gerbers/gerbers.zip)

## components

here's a quick breakdown of the parts used on the board:

| component | quantity | purpose |
|---|---|---|
| soic-8 microcontroller | 1 | led pattern control and button input |
| 13.56 mhz nfc chip | 1 | contactless nfc tag with pcb antenna |
| through-hole smd leds | 5 | bow and cheek lighting |
| coin cell battery (cr1632) | 1 | onboard power supply |
| resistors | 6 | led current limiting and pull-ups |
| capacitors | 3 | power rail decoupling |
| slide switch | 1 | power on / off |
| push button | 1 | cycle bow and cheek light modes |

## bill of materials

you can find the full cost breakdown in [`bom/bom.csv`](bom/bom.csv).

| item no. | name | qty | unit | price | total |
|---|---|---|---|---|---|
| 1 | panasonic cr1632 3v lithium coin cell battery | 1 | usd | 1.60 | 1.60 |
| 2 | jlcpcb pcb + standard pcba (5 boards) | 1 | usd | 83.17 | 83.17 |
| | **total** | | **usd** | | **84.77** |

## production

pick-and-place and assembly files for jlcpcb pcba are stored in the `production` folder:
- [cpl file](production/CPL.csv)
- [jlcpcb assembly bom](production/JLCPCB-Bill.csv)

## repository structure

```text
C3TE/
|
|-- README.md
|
|-- assets/
|   |-- jlcpcb-order.png
|   |-- pcb-back.png
|   |-- pcb-front.png
|   |-- pcb-layout.png
|   \-- schematic.png
|
|-- 3d/
|   \-- 3d_pcb.step
|
|-- bom/
|   \-- bom.csv
|
|-- gerbers/
|   \-- gerbers.zip
|
|-- production/
|   |-- CPL.csv
|   \-- JLCPCB-Bill.csv
|
\-- schematic/
    \-- schematic.pdf
```

## jlcpcb order

![jlcpcb order screen](assets/jlcpcb-order.png)
