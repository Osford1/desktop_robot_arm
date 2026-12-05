# Desktop robot arm — serial joint control

**A 3-joint arm plus gripper on four steppers, driven from the Arduino IDE's serial monitor.** Type an
angle per joint and it moves there with acceleration-limited motion while the other joints keep
running — no blocking `delay()` in the motion path.

Firmware sketch, not a library: one file, Arduino UNO, CNC Shield V3, AccelStepper. The repo also holds
the arm's CAD (STEP, printed-part STLs, draft BOM) and clips of the gearboxes it uses.

![Arm V1 moving](docs/images/arm-v1-motion.gif)

## Commands

Open the serial monitor at **115200 baud** and type one line per command:

| Command | Effect |
| --- | --- |
| `ALL a b c` | move all three joints at once — `a`, `b`, `c` are joint angles in degrees (`ALL 0 30 -20`) |
| `J1 <deg>` | joint 1 to an angle |
| `J2 <deg>` | joint 2 to an angle — mapped to the A pins (12/13), which some clone shields do not break out |
| `J3 <deg>` | joint 3 to an angle |
| `G <steps>` | gripper move, **relative** to where it is now; negative goes the other way |
| `GOTO <steps>` | gripper move to an **absolute** step position |
| `GINV 0\|1` | invert the gripper direction in software, for when the gripper is assembled mirrored |

Joint angles are whole degrees (the parser uses `strtol`, so `J1 12.5` becomes 12°) and are converted
to steps with the joint's gear ratio; negative angles are accepted. Angles are absolute from the
power-on position. Every line received is echoed back as `RX: [...]`.

## CAD

![Desktop robot arm, CAD](docs/images/desktop-robot-arm-cad.png)

| File | What it is |
| --- | --- |
| `cad/desktop-robot-arm.step` | Full arm assembly, base to gripper |
| `cad/gearboxes/` | The gearbox designs on their own: two-phase cycloidal planetary v1 and v2, cycloidal planetary 10:1 |
| `cad/stl/` | Printed parts; sizes in `cad/stl/parts.csv`. The assembly holds more than one gearbox version, so not every part is needed for one build |
| `cad/BOM.md` | Printed and bought parts (draft: items marked CHECK still to confirm) |

Exported from Fusion; units are millimetres.

## Hardware

| Item | What I used |
| --- | --- |
| Board | Arduino UNO |
| Shield | CNC Shield V3 |
| Drivers | 4 × step/dir drivers |
| Motors | 3 × stepper on the joints, 1 × stepper on the gripper |
| Microstepping | 1/8 (`MICROSTEPS = 8`, matched to the shield's MS jumpers) |
| Gearboxes | 25:1 (joint 1), 100:1 (joint 2), 10:1 (joint 3) |

## Pin map

| Axis | Function | STEP | DIR | Shield axis |
| --- | --- | --- | --- | --- |
| Joint 1 | `j1` | 2 | 5 | X |
| Joint 2 | `j2` | 12 | 13 | A |
| Joint 3 | `j3` | 4 | 7 | Z |
| Gripper | `g` | 3 | 6 | Y |
| All drivers | `EN` | 8 | — | enable, active low |

## How the motion works

- **Angle → steps**: `steps = (angle / 360) × 200 × MICROSTEPS × gear_ratio`. One motor revolution is
  200 full steps, so joint 2 at 100:1 needs 160,000 steps per output revolution — fine at a few degrees
  per command, and a reminder that the high-ratio joint is slow.
- **Non-blocking**: the main loop calls `run()` on each `AccelStepper` every iteration, so all four move
  together and new serial commands are parsed while the arm is still travelling. Nothing waits for a
  move to finish.
- **Acceleration-limited**: each motor has its own max speed and acceleration, so a joint does not start
  at full speed.
- **Enable pin**: `setup()` drives `EN` to enable all four drivers and the sketch never releases them,
  so the motors stay energised (and warm) while powered.

## Knobs

| Constant | File | Default | What it does |
| --- | --- | --- | --- |
| `MOTOR_STEPS` | `joint_control.c` | 200 | full steps per motor revolution (1.8°/step) |
| `MICROSTEPS` | `joint_control.c` | 8 | must match the shield's MS jumpers |
| `GR1`, `GR2`, `GR3` | `joint_control.c` | 25.0, 100.0, 10.0 | gearbox ratio per joint |
| `MAX_SPEED_1..3`, `ACCEL_1..3` | `joint_control.c` | 8000, 1600 | joint speed (steps/s) and acceleration (steps/s²) |
| `MAX_SPEED_G`, `ACCEL_G` | `joint_control.c` | 400, 200 | gripper limits, deliberately slow |
| `X_STEP`/`X_DIR` … | `joint_control.c` | see pin map | pin assignments |
| `EN_ACTIVE_LOW` | `joint_control.c` | `true` | most CNC shields are active low |

## Software requirements

- Arduino IDE (or `arduino-cli`) with the Arduino AVR boards core for the UNO
- The **AccelStepper** library by Mike McCauley (Library Manager → search "AccelStepper")

## Installation and upload

The file is `.c`, but the Arduino IDE only builds `.ino` sketches, so copy it into a sketch folder of
the same name first:

```bash
git clone https://github.com/Osford1/desktop_robot_arm.git
mkdir joint_control
cp desktop_robot_arm/Joint_control/joint_control.c joint_control/joint_control.ino
```

1. Open `joint_control/joint_control.ino` in the Arduino IDE.
2. Install AccelStepper if you have not already.
3. Select **Arduino UNO** and the right port, then upload.
4. Set the CNC shield's microstepping jumpers to 1/8, or change `MICROSTEPS` to match.
5. Open the serial monitor, set **115200 baud** and line ending **Newline** (the parser acts on `
`),
   and type a command. The board prints `Controller is ready!` and the command list on reset.

## Project structure

```text
Joint_control/joint_control.c   the firmware (rename to .ino to build, see above)
cad/
  desktop-robot-arm.step        full arm assembly, base to gripper
  gearboxes/                    the three gearbox designs as separate STEP files
  stl/                          printed parts; sizes in stl/parts.csv
  BOM.md                        draft bill of materials (items marked CHECK still to confirm)
docs/images/, docs/videos/      photos, renders, GIF previews and the original clips
```

## Troubleshooting (errors I actually hit)

| Symptom | Cause | Fix |
| --- | --- | --- |
| Nothing moves but the sketch runs | drivers disabled | check `EN_PIN` wiring and `EN_ACTIVE_LOW` |
| A joint runs backwards | coil pairs swapped | swap that axis's DIR polarity or invert the gear-ratio sign |
| Motion is coarse or fast | microstepping jumpers | set `MICROSTEPS` to the jumper setting |
| Joint travels the wrong distance | wrong gear ratio | count the gearbox stages and fix `GR1`/`GR2`/`GR3` |
| Serial input ignored | baud mismatch | 115200 in the monitor |
| Arm slams into its stop | no soft limits | this sketch has none — command small moves and add limits before leaving it alone |
| Gripper closes instead of opening | assembled mirrored | `GINV 1` inverts it without rewiring |
| A joint only moves once then stops | relative vs absolute confusion | `G` is relative and accumulates; `GOTO` is absolute |

## Status

Worked on the bench: all four axes move, `ALL` and per-joint commands both work, gripper steps respond.
No limits, no homing, no feedback — the drivers are open-loop, so the arm only knows where it is
because it started somewhere known. Treat any published angle as relative to the power-on position.

Known limitations, from reading the code:

- No soft limits, no homing, no position feedback.
- Joint angles are integers only (see Commands).
- `MAX_SPEED_1..3` is 8000 steps/s. AccelStepper's own documentation puts the practical ceiling at
  about 4000 steps/s on a 16 MHz board, shared across all motors, so the joints will not reach the
  configured top speed.
- The firmware has not been compiled as part of this cleanup (no Arduino toolchain on the machine
  that did it); it is unchanged from the version that ran on the bench.

## Pictures

Arm V1 on the bench, in motion:

![Desktop robot arm V1 in motion](docs/images/arm-v1-in-motion.jpg)

The gearboxes are composed of three designs, each printed and driven
before the arm was built.

![Gearbox assembly, black housing](docs/images/gearbox-black-assembly.gif)
*100:1 2 phase cycloidal planetary gearbox*
[video: gearbox-black-assembly.mp4](docs/videos/gearbox-black-assembly.mp4)

![Gearbox on the bench, driven](docs/images/gearbox-bench-run.gif)
*25:1 2 phase spur geared planetary gearbox*
[video: gearbox-bench-run.mp4](docs/videos/gearbox-bench-run.mp4)

![Purple ring gear, hand held](docs/images/gearbox-purple-ring-handheld.gif)
*25:1 2 phase spur gear planetary gearbox*
[video: gearbox-purple-ring-handheld.mp4](docs/videos/gearbox-purple-ring-handheld.mp4)


![Gearbox, purple output hub](docs/images/gearbox-purple-assembly.gif)
*10:1 single phase cycloidal planetary gearbox*
[video: gearbox-purple-assembly.mp4](docs/videos/gearbox-purple-assembly.mp4)

![Gearbox output face](docs/images/gearbox-output-face-demo.gif)
*20:1 cycloidal drive*
[video: gearbox-output-face-demo.mp4](docs/videos/gearbox-output-face-demo.mp4)


![Beige ring gear, hand held](docs/images/gearbox-beige-ring-handheld.gif)
*20:1 cycloidal drive with the cap open*
[video: gearbox-beige-ring-handheld.mp4](docs/videos/gearbox-beige-ring-handheld.mp4)

![Gripper, bench test](docs/images/gripper-demo.gif)
*Gripper on the arm, bench test.*
[video: gripper-demo.mp4](docs/videos/gripper-demo.mp4)

[Video: arm-v1-motion.mp4](docs/videos/arm-v1-motion.mp4) (the arm clip at the top of this page).

## Credits

AccelStepper by Mike McCauley (see [AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/)).
CNC Shield V3 pin conventions follow the common Arduino CNC shield layout.

MIT, see `LICENSE`.
