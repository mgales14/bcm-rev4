# BCM Rev 4 — Body Control Module

> Ford Motor Company · Vehicle Electronics Group  
> Status: **VERIFIED** · AEC-Q100 Qualified

---

## Overview

6-layer body control module PCB designed in KiCAD 8 for a Ford vehicle program. Manages interior lighting arrays, dual-motor door lock actuation, and power window motor control over a LIN bus backbone.

## Design Highlights

- **Stackup**: 6-layer (Signal / GND / Power / Signal / GND / Signal)
- **Layer count**: 6
- **Board size**: 120mm × 80mm
- **Operating range**: −40°C to +125°C
- **Supply voltage**: 12V automotive nominal (9V–16V tolerance)
- **Key ICs**: LIN transceiver, gate drivers, dual H-bridge motor controllers

## Simulation

Full SPICE transient simulation performed prior to layout:

- MOSFET switching node waveforms validated at 9V, 12V, 16V supply
- Inductive load clamping verified — TVS diode selection confirmed
- Thermal modeling for H-bridge under stall condition

## Compliance

- AEC-Q100 Grade 1 component selection throughout
- DRC and ERC clean at tape-out
- EMC layout rules: stitching vias on all layer transitions, guard rings on analog inputs

## Files

```
bcm-rev4/
├── kicad/
│   ├── bcm_rev4.kicad_sch       # Schematic
│   ├── bcm_rev4.kicad_pcb       # PCB layout
│   └── bcm_rev4.kicad_pro       # Project file
├── simulation/
│   └── spice/
│       ├── mosfet_switching.asc  # LTspice transient sim
│       └── inductive_clamp.asc   # TVS validation sim
├── fabrication/
│   ├── gerbers/                  # Production Gerbers
│   └── bom.csv                   # Bill of materials
└── docs/
    └── design_notes.md           # Design rationale
```

## Tools Used

`KiCAD 8` `LTspice` `AEC-Q100` `LIN 2.2A` `MOSFET` `H-Bridge`

---

*Note: Schematic shown is a representative block diagram. Proprietary Ford IP not included.*
