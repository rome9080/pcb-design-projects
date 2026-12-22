# PCB Design Projects

Small KiCad boards built as practice for my [machine health node](https://github.com/rome9080/machine-health-node), a 4-layer FPGA board for monitoring machine vibration. Each folder covers one skill I needed for the main board and has its own README with the design decisions.

| # | Project | What I practiced | Status |
|---|---------|------------------|--------|
| 1 | [LED board](01-led-board/) | Full flow: schematic, ERC, footprints, layout, routing, DRC, 3D view | Done, ERC and DRC clean |
| 2 | [555 timer blinker](02-555-blinker/) | Passive footprints, power flags, ground pour, silkscreen, Gerber and drill export | Done, ERC and DRC clean, Gerbers checked |
| 3 | [5 V buck converter](03-buck-converter/) | Reading a datasheet to pick parts, net classes for power traces, ground plane with stitching vias, Gerber and drill export | Done, ERC clean, DRC 0 errors (1 cosmetic silkscreen warning), Gerbers checked, not built yet |

More projects will be added to this table as they are finished.
