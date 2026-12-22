# 5 V buck converter board

A 30 x 25 mm two-layer KiCad board that turns a 7 V to 24 V input (a 12 V adapter is the typical case) into a fixed 5 V output, rated up to 2 A, using a Diodes Inc. AP63205 switching regulator. It is the third project in a series of practice boards that lead up to the [machine health node](https://github.com/rome9080/machine-health-node). This one covers reading a datasheet to pick parts, power-trace widths with net classes, a ground plane with stitching vias, and exporting Gerber and drill files for a board I plan to build.

![3D view of the buck converter board](3d-view.png)

## Circuit

The AP63205 switches its input on and off about 1.1 million times a second. An inductor (L1) stores energy while the switch is on and releases it while the switch is off, and the output capacitors (C2, C3) smooth the result into a steady voltage. The chip watches the output on its FB pin and adjusts how long the switch stays on, so the output holds at 5 V.

![Schematic](schematic.png)

| Ref | Part | Footprint |
|-----|------|-----------|
| U1 | AP63205WU-7 buck regulator | Package_TO_SOT_SMD:TSOT-23-6 |
| L1 | 4.7 uH, Bourns SRN6045TA-4R7M | Inductor_SMD:L_Bourns_SRN6045TA |
| C1 | 10 uF ceramic, input | Capacitor_SMD:C_1206_3216Metric |
| C2, C3 | 22 uF ceramic, output | Capacitor_SMD:C_1206_3216Metric |
| C4 | 100 nF ceramic, bootstrap | Capacitor_SMD:C_0603_1608Metric |
| J1, J2 | 2-pin screw terminal, 5.08 mm pitch (input, output) | TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal |
| TP1, TP2, TP3 | Test points: VIN, 5V, GND | TestPoint:TestPoint_Pad_D2.0mm |

The written spec and parts requirements are in `spec.txt`.

## Design decisions

- **Why a buck converter.** A linear regulator would burn the difference between input and output as heat, which is (VIN minus 5 V) times the load current. A switching regulator moves energy instead, so far less is wasted. The output is roughly the input multiplied by the fraction of time the switch is on: 5 divided by 12 is about 0.42 at a 12 V input.
- **Part choice.** The AP63205 accepts 3.8 V to 32 V in, gives a fixed 5 V out and handles up to 2 A. The external parts follow the datasheet's typical application circuit and recommended-component table.
- **Bootstrap capacitor (C4).** Placed between the BST and SW pins. It supplies the gate voltage for the chip's high-side switch.
- **EN pin.** Tied to VIN so the chip starts whenever power is present.
- **FB pin.** The chip is the fixed 5 V version, so FB is wired to the 5V output.
- **Power flags.** One PWR_FLAG on VIN and one on GND marks where external power enters, so ERC does not report undriven power nets.
- **Input current estimate.** Assuming 90 percent efficiency (an assumption, not a measurement), 5 V times 2 A is 10 W out, so the input current is 10 divided by (0.9 times 12), about 0.93 A at 12 V in, and 10 divided by (0.9 times 7), about 1.59 A at 7 V in.
- **Net classes and trace widths.** The VIN, 5V and SW nets are in a class with 1 mm tracks and 0.2 mm clearance; everything else uses the 0.25 mm default. Where a power track meets a chip pad (0.7 mm wide) it narrows to 0.5 mm. The routed board has 20 segments at 1 mm, 11 at 0.5 mm, 2 at 0.3 mm and 3 at 0.25 mm, all on the top layer. The 1 mm width is a rough rule of thumb of mine for these currents, not a calculated limit.
- **Placement.** C1 sits directly under U1 so the input capacitor's loop is short. C4 is beside U1 and L1 is next to the SW pin. J1 and J2 are on opposite board edges with their wire entries facing outward.
- **Ground plane.** The whole bottom layer is a GND zone with 0.5 mm clearance and thermal reliefs on the GND pads of the terminals. Five 0.6 mm vias (0.3 mm drill) connect the top-layer GND pads (C1, U1 pin 4, C2, C3 and TP3) to the plane. TP3 is a surface-mount pad, so it needed its own via.
- **Silkscreen.** Reference designators only; component values are not printed.

![Top copper and silkscreen from the exported Gerbers](layout.png)

## Checks

- ERC: 0 errors, 0 warnings
- DRC: 0 errors, 0 unconnected items, 0 schematic parity problems, 1 warning (the J1 outline on the silkscreen touches the board edge, so the fab will clip it; this is cosmetic)
- Exported Gerber and drill files opened in KiCad's Gerber Viewer: the outline is closed; the bottom copper is a solid plane ending about 0.5 mm inside the edge, with thermal spokes on the GND pads and full clearance rings around the VIN and 5V pads; and the drill file has 9 holes (four 1.3 mm terminal holes and five 0.3 mm vias)
- Not fabricated, not tested

![Bottom copper from the exported Gerbers](gerber-viewer-bottom.png)

![Drill holes from the exported drill file](gerber-viewer-drill.png)

## Known limitations

- Not built or measured, so efficiency, ripple and temperature are unknown.
- Copper is standard 1 oz (0.035 mm). The datasheet's layout guidance recommends 2 oz copper on both layers for the full 2 A, so full-load performance is not validated.
- The footprints were checked by name and, for U1, against the datasheet's 0.95 mm pad pitch. The L1 pad layout against the Bourns drawing, and the terminal block hole and pad sizes against the exact part bought, still need checking before ordering.
- Ceramic capacitors lose capacitance under DC voltage. The 10 uF input capacitor sees up to 24 V and the 22 uF output capacitors see 5 V. I have not checked the real values against the manufacturer's DC-bias data.
- No fuse, no reverse-polarity protection and no input undervoltage divider on EN. No mounting holes.
- The FB track is drawn at 1 mm width although it carries almost no current.
- The NPTH drill file is empty because the board has no unplated holes.
- Stock and lead time for the Bourns inductor were not verified.

## Files

- `03-buck-converter.kicad_sch`: schematic
- `03-buck-converter.kicad_pcb`: board layout
- `03-buck-converter.kicad_pro`: project settings
- `spec.txt`: spec and parts list
- `gerbers/`: Gerber layers (F.Cu, B.Cu, F.Mask, B.Mask, F.Silkscreen, Edge.Cuts), drill files (`PTH` plated, `NPTH` unplated) and the `.gbrjob` summary. No paste layer, because the board is meant to be hand soldered.

Made with KiCad 10.
