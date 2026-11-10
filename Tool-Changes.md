# Tool Changes

With a tool change mode set in `$341`, an M6 in a job stops it until the tool is changed.

The job screen (or the main screen, for a job started from a host) shows `Change to T2, then Resume`. Change the bit and tap **Resume**: that acknowledges the tool change and the job continues. The touchscreen acts as the cycle start button, since there is no cycle start pin when J2 pin 4 is used for a toolsetter (see [[Board Map and Wiring]]).

## Measuring each tool on the toolsetter

With a toolsetter, `$341=3` measures each new tool and sets the tool length offset before the job goes on.

| Setting | Value | Meaning |
|---|---|---|
| `$341` | 3 | On M6, go up to the Z home position and wait for the tool change. Resume then probes on the toolsetter at G59.3. |
| `$65` | 8 | Use the toolsetter input for that probe (bit 3 of the probing options) |
| `$342` | 50 | How far down to probe from the G59.3 Z, the same as the Tool setter panel |

Set G59.3 first with **Set here** on the Tool setter panel (see [[Jog and Probing]]). Without it, the screen warns `toolsetter position not set!`, because grblHAL would go to machine 0,0,0.

## Workflow

1. Home.
2. Probe Z with the first tool.
3. Measure the first tool on the Tool setter panel. This sets the reference.
4. Run the job. Each M6 measures the new tool and keeps the same Z0 on the work.

Homing clears the reference, so measure the first tool again after homing.

A job resumed from a line does not replay tool changes before that line. Load the right tool and measure it before resuming. See [[Running Jobs]].
