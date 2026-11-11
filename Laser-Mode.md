# Laser Mode

One firmware serves both a CNC and a laser. Each board keeps its own settings, and the screen follows `$32` (laser mode). On the DLC32 the laser uses the PWM output on GPIO 32.

## What changes in laser mode

- **Tools tab:** the Spindle button becomes **Laser test**. It test-fires at `TFT_LASER_TEST_POWER` (1%) while held, and turns off when released, or after `TFT_LASER_TEST_MAX_MS` (5 s) at the latest. It sends `G1 F.. M3 S..` (M3 with G0 would stay off), then `M5`. The full power M3 of the CNC Spindle button is never sent.
- **Frame:** traces the outline with the laser at `TFT_LASER_FRAME_POWER` (1%, or 0 for laser off): G0 to the first corner, G1 with M4 around it, then `M5`. M4 scales the power with speed, so the laser is off while stopped. **Stop** on the confirm panel stops it.
- **Status bar:** no spindle badge.
- **Probe tab:** the tool setter panel is hidden.
- **Job screen:** shows the laser override and power as a percentage of `$30`.
- **Resume from line:** no spin-up dwell. It goes up to the Z home position only when Z is homed, so a laser without Z homing works, and moves to the file's Z with the laser off.
- **Z:** jogging, Zero Z, Go Z0 and the touch plate work as on the CNC, for a motorized Z.

Tool changes (`$341`) and the toolsetter do not apply to a laser.

## Settings to check after flashing a laser board

| Setting | Typical value | Meaning |
|---|---|---|
| `$32` | 1 | Laser mode |
| `$30` | 1000 | S value for 100% power |
| `$31` | 0 | Minimum S |
| `$33` | 1000 | PWM frequency, Hz |
| `$22` / `$23` | | Homing enable and direction |

## Options

| Define | Default | Notes |
|---|---|---|
| `TFT_LASER_TEST_POWER` | 1.0 | Laser test fire power, % |
| `TFT_LASER_TEST_MAX_MS` | 5000 | Longest test fire, ms |
| `TFT_LASER_FRAME_POWER` | 1.0 | Frame power, %, 0 for laser off |

Set them in `my_machine.h`, see [[Configuration]].
