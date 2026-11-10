# Jog and Probing

## Jog screen

- **Step jogging** of X, Y and Z in 0.1, 1, 10 or 100 mm steps. **Stop** cancels a jog.
- **Zero XY**, **Zero Z**: set work zero at the current position (`G10 L20 P0`).
- **Go XY0**, **Go Z0**: jog to work zero. Stop cancels it. Go XY0 does not lift Z first.
- **Spindle**: tap twice to start at `TFT_SPINDLE_RPM`, once to stop. In laser mode this is a **Laser** test fire button instead, see [[Laser Mode]].

Jog feeds are `TFT_JOG_FEED` (X/Y) and `TFT_JOG_FEED_Z`. See [[Configuration]].

## Probe Z (touch plate)

Set the plate thickness in `my_machine.h`. It defaults to 0:

```c
#define TFT_PROBE_THICKNESS 20.0f   // mm
```

1. Open **Probe Z**. The panel shows the probe input live, so you can touch the clip to the plate and check it registers before starting.
2. Start the probe. It goes down at `TFT_PROBE_FEED` for up to `TFT_PROBE_DISTANCE`, backs off, and probes again slowly from 2 mm above.
3. Z0 is set on the work surface (plate contact minus the plate thickness) and the bit lifts `TFT_PROBE_RETRACT` above the plate.

A failed probe, Stop or Reset drops the remaining steps, so no zero is ever set from a failed probe.

## Tool setter

Needs `TOOLSETTER_ENABLE` and a switch on J2 pin 4, see [[Board Map and Wiring]]. The Tool setter controls are on the Probe Z panel. They measure tool length on a fixed toolsetter so you can change bits without re-zeroing Z on the work.

### Set the setter position (once)

Jog the bit a few mm above the setter and tap **Set here** twice. This saves the machine position as G59.3, the same place grblHAL's `$341` tool change modes use.

Start high enough for longer tools: the probe goes down at most `TFT_PROBE_DISTANCE` from there.

### Measure

Needs Z homed.

1. Z goes up to the Z home position, moves over the setter, then down to the saved G59.3 Z.
2. It probes fast, then slow, with the toolsetter input.
3. The first measurement after homing sets the reference (`$TLR`). Measure it right after Probe Z on the first tool.
4. Later tools get a tool length offset (`G43.1`) from that reference, so Z0 on the work stays valid.

Homing clears the reference. A failed probe, Stop or Reset drops the remaining steps.

The panel shows the setter input live, the saved position and the active offset. Probing goes back to the touch plate input when it is done.

### Typical tool change by hand

1. Home, Probe Z with the first tool, then Measure. This sets the reference.
2. Run the first job.
3. Change the bit, then Measure. The new offset is applied.
4. Run the next job. Z0 on the work is unchanged.

For M6 tool changes inside one file, see [[Tool Changes]].
