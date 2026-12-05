# Bill of materials: desktop robot arm

Draft generated from the Fusion assembly `Connectors` on 2026-12-04. Items marked **CHECK** still
need confirming against the real build.

## Files

| File | What it is |
|---|---|
| `desktop-robot-arm.step` | Full arm assembly (base to gripper) |
| `gearboxes/gearbox-2-phase-cycloidal-planetary-v1.step` | Two-phase cycloidal planetary gearbox, version 1 |
| `gearboxes/gearbox-2-phase-cycloidal-planetary-v2.step` | Version 2 (the backlash fix described in the portfolio) |
| `gearboxes/gearbox-cycloidal-planetary-10-to-1.step` | Cycloidal planetary, 10:1 |
| `stl/` | 60 printed parts; sizes and volumes in `stl/parts.csv` |

The assembly holds more than one gearbox version, so not every STL is needed for one build:
CHECK which parts the current arm uses before printing a full set.

## Bought parts (not in `stl/`)

| Part | From the model / firmware | Qty | Source |
|---|---|---|---|
| NEMA 17 stepper motor | `Nema 17 motor`, firmware README | 4 (3 joints + gripper) | CHECK |
| Small bearing, 14 mm OD × 5 mm | `Bearing 1`–`6` | 6 | CHECK (ID) |
| Large bearing, 47 mm OD × 7 mm | `Large bearing` | 1 | CHECK (ID) |
| Arduino UNO | firmware README | 1 | |
| CNC Shield V3 | firmware README | 1 | |
| Step/dir stepper drivers | firmware README | 4 | CHECK (model) |
| Fasteners | | CHECK | |
