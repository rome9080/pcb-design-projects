# LED board

A single-sided KiCad board with a 2-pin header, a current-limiting resistor and a red LED. It is the first project in a series of practice boards that lead up to the machine health node.

![3D view of the LED board](3d-view.png)

## Circuit

Header pin 1 (+3V3) goes through R1 and D1 and returns to header pin 2 (GND).

| Ref | Part | Footprint |
|-----|------|-----------|
| J1 | 2-pin header | PinHeader_1x02_P2.54mm_Vertical |
| R1 | 150 ohm | R_0805_2012Metric |
| D1 | Red LED | LED_0805_2012Metric |

## Design decisions

- **Supply: 3.3 V.** A common logic rail, and the same one the machine health node uses for its FPGA, IMU and flash.
- **Resistor value.** Resistor voltage = supply voltage minus LED forward voltage = 3.3 V - 2.0 V = 1.3 V. For a 10 mA target, 1.3 V divided by 0.010 A = 130 ohm. 130 ohm is not a standard E12 value, so I rounded up to 150 ohm, which gives about 8.7 mA (1.3 V divided by 150 ohm). Rounding up in resistance keeps the LED current on the safe side.
- **0805 parts.** Large enough to hand solder with a normal iron. Smaller sizes need hot air.
- **Power flags.** The header pins are passive, so ERC reports the GND and +3V3 power inputs as undriven. A PWR_FLAG on each net marks where external power enters the board.
- **Placement.** D1 is rotated so the ratsnest line from R1 reaches its anode pad without crossing the GND pad.
- **Routing.** All three tracks are on F.Cu at the default width. The currents here are a few milliamps.

## Checks

- ERC: 0 errors, 0 warnings
- DRC: 0 violations, 0 unconnected items, 0 schematic parity problems
- Not fabricated

## Files

- `led-board.kicad_sch`: schematic
- `led-board.kicad_pcb`: board layout
- `led-board.kicad_pro`: project settings
