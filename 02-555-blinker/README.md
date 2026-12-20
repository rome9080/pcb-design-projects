# 555 timer blinker

A 40 x 30 mm two-layer KiCad board where an NE555 timer flashes a 5 mm LED about 1.5 times a second, with no microcontroller or code. It is the second project in a series of practice boards that lead up to the [machine health node](https://github.com/rome9080/machine-health-node). This one covers passive footprints, power flags, a ground pour, silkscreen, and exporting Gerber and drill files.

![3D view of the 555 blinker](3d-view.png)

## Circuit

The NE555P runs in astable mode: a capacitor charges through R1 and R2, the chip flips its output when the capacitor reaches two thirds of the supply, and it flips back when the capacitor drains to one third. The output drives the LED through R3.

![Schematic](schematic.png)

| Ref | Part | Footprint |
|-----|------|-----------|
| U1 | NE555P timer | Package_DIP:DIP-8_W7.62mm |
| R1 | 1 kohm | R_0805_2012Metric |
| R2 | 47 kohm | R_0805_2012Metric |
| R3 | 330 ohm | R_0805_2012Metric |
| C1 | 10 uF, polarized | CP_Radial_D5.0mm_P2.00mm |
| C2 | 10 nF | C_0805_2012Metric |
| D1 | LED | LED_D5.0mm |
| J1 | 2-pin power header (+5V, GND) | PinHeader_1x02_P2.54mm_Vertical |

## Design decisions

- **Blink rate.** Frequency = 1.44 divided by ((R1 + 2 x R2) x C1). With R1 = 1 kohm, R2 = 47 kohm and C1 = 10 uF, R1 + 2 x R2 = 95 kohm, and 95 kohm x 10 uF = 0.95 s, so the frequency is 1.44 divided by 0.95, about 1.5 Hz. This is calculated, not measured, because the board was not built.
- **LED resistor.** About 3 V (5 V supply minus roughly 2 V across the LED) divided by 330 ohm gives about 9 mA, well inside what a standard LED and the 555 output can drive.
- **Pin 5 (CONT).** Tied to ground through a 10 nF capacitor, C2, which keeps noise off the internal reference so the timing stays steady.
- **Pin 4 (RESET).** Tied to +5V so the chip never resets.
- **Pins 2 and 6 joined.** Both watch the timing capacitor: pin 6 detects "full" and pin 2 detects "empty".
- **Power flags.** J1's pins are passive, so ERC reports undriven power nets. A PWR_FLAG on the +5V net and one on the GND net marks where external power enters.
- **Mixed footprints on purpose.** Passives are 0805 surface-mount, while the chip, LED, electrolytic capacitor and header are through-hole, so the board practices both.
- **Routing.** 23 track segments at 0.2 mm, 20 on the top layer and 3 on the bottom, with no vias. The +5V link between pins 4 and 8 runs on the bottom layer under the chip so it can cross the pin 2 to pin 6 track on the top layer. Currents here are a few milliamps, so track width is not a limit.
- **Ground pour.** A GND zone fills the bottom layer with 0.5 mm clearance and thermal reliefs on the pads. C2's GND pad is surface-mount (top layer only), so it connects by a short top-layer track to C1's through-hole GND pad, which touches the pour.
- **Silkscreen.** Reference designators, J1 pin labels (+5V, GND) and the board name are on F.Silkscreen. Component values are on the F.Fab layer and are not printed.

![Board layout](layout.png)

## Checks

- ERC: 0 errors, 0 warnings
- DRC: 0 violations, 0 unconnected items, 0 schematic parity problems
- Gerber and drill files opened in KiCad's Gerber Viewer: outline closed, copper, mask and silkscreen layers present
- Not fabricated, not tested

![Gerber viewer](gerber-viewer.png)

## Known limitations

- No decoupling capacitor next to the VCC pin. A real design would add a 0.1 uF capacitor there, and the next boards in this series do.
- No mounting holes.
- 5 V only, with no reverse-polarity protection on J1.

## Files

- `02-555-blinker.kicad_sch`: schematic
- `02-555-blinker.kicad_pcb`: board layout
- `02-555-blinker.kicad_pro`: project settings
- `gerbers/`: Gerber layers (copper, mask, paste, silkscreen, edge cuts), drill files (`PTH` plated, `NPTH` unplated) and the `.gbrjob` summary

Made with KiCad 10.0.
