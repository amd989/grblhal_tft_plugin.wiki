# Jog and Probing

## Jog tab

- **Position:** the large X, Y and Z cells show the work position (or the machine position, set on the Tools tab).
- **Jog pad:** X and Y, including the diagonals, with **Stop** in the middle. **Z+** and **Z-** are on the bar next to it.
- **Step:** the button next to the pad. Tap it for the next size, hold it to go back one: 0.1, 1, 10, 100 mm, then **Cont.** In Cont. a jog runs while you hold a direction and stops when you let go.
- **Go XY0**, **Go Z0:** jog to work zero. Stop cancels it. Go XY0 does not lift Z first.

### Set work zero

Tap a position cell while idle. A small panel opens:

- on X or Y: **Zero X** or **Zero Y**, or **Zero XY**
- on Z: **Zero Z**, or **Probe Z**, which opens the Probe tab

Zeroing uses `G10 L20 P0` at the current position. **Cancel** closes the panel.

Jog feeds are `TFT_JOG_FEED` (X/Y) and `TFT_JOG_FEED_Z`. See [[Configuration]].

## Probe tab

### Touch plate

Set the plate thickness in `my_machine.h`. It defaults to 0:

```c
#define TFT_PROBE_THICKNESS 20.0f   // mm
```

1. The **Touch plate** panel shows the probe input live (`Probe: open` or `Probe: touching`). Touch the clip to the plate to check it registers.
2. Tap **Probe**. Z goes down at `TFT_PROBE_FEED` for up to `TFT_PROBE_DISTANCE`, backs off, and probes again slowly from 2 mm above.
3. Z0 is set on the work surface (plate contact minus the plate thickness) and the bit lifts `TFT_PROBE_RETRACT` above the plate.

A failed probe, Stop or Reset drops the remaining steps, so no zero is ever set from a failed probe.

### Tool setter

Needs `TOOLSETTER_ENABLE` and a switch on J2 pin 4, see [[Board Map and Wiring]]. The **Tool setter** panel measures tool length on a fixed setter, so you can change bits without zeroing Z on the work again. It is hidden in laser mode.

#### Set the setter position (once)

Jog the bit a few mm above the setter and confirm **Set here** (see [[Screen Layout]]). This saves the machine position as G59.3, the same place grblHAL's `$341` tool change modes use.

Start high enough for longer tools: the probe goes down at most `TFT_PROBE_DISTANCE` from there.

#### Measure

Needs Z homed.

1. Z goes up to the Z home position, moves over the setter, then down to the saved G59.3 Z.
2. It probes fast, then slow, with the toolsetter input.
3. The first measurement after homing sets the reference (`$TLR`). Measure right after probing the first tool on the plate.
4. Later tools get a tool length offset (`G43.1`) from that reference, so Z0 on the work stays valid.

Homing clears the reference. A failed probe, Stop or Reset drops the remaining steps.

The panel shows the setter input live, the saved position, and whether the reference is set with the active offset. Probing goes back to the touch plate input when it is done.

#### Typical tool change by hand

1. Home, probe the first tool on the plate, then Measure. This sets the reference.
2. Run the first job.
3. Change the bit, then Measure. The new offset is applied.
4. Run the next job. Z0 on the work is unchanged.

For M6 tool changes inside one file, see [[Tool Changes]].
