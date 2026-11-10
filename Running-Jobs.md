# Running Jobs

Needs `SDCARD_ENABLE` in `my_machine.h`.

## Files screen

**Files** on the main screen lists folders and G-code files: `.nc`, `.ngc`, `.gcode`, `.tap`, `.txt` and the other extensions grblHAL's `$F` accepts.

- Hidden files are left out.
- Names longer than 40 characters are left out. grblHAL cannot run them.
- Opening the screen mounts the card, so a card inserted after boot works too.

## Starting a job

Tap a file. A confirmation panel opens. Confirm to run it with `$F=<path>` from the current work zero. The machine must be idle.

## Frame

**Frame** on the confirm panel traces the outline of the file before you run it.

It reads the file for the X/Y extent of its moves and jogs around that rectangle at the current Z. **Raise Z first.**

- Absolute and relative moves, mm and inch are handled.
- Arcs count at their true extent.
- G53, G92, G10, G28/G30 and probing lines are left out.

Stop on the jog screen cancels the rest of the trace.

## Job screen

The job screen opens by itself whenever a job starts, including one started from a host. It shows:

- Progress, current line and elapsed time
- Feed and spindle override: -10%, back to 100%, +10%
- **Hold / Resume**
- **Stop** (tap twice): motion ramps down, spindle and coolant turn off, the job ends and the position is kept

The screen tells a finished job from a stopped one.

## Running alongside a host

While a job runs, grblHAL ignores everything from the serial port except real-time commands (`?`, `!`, `~` and overrides). A host like CNCjs can watch, hold and resume, but not send G-code.

## A safe first job

`examples/tft-test-air.nc` in the plugin repo cuts air: ten 20 mm squares in X/Y with relative moves and the spindle off. Copy it to the SD card, jog to the middle of the bed, raise Z, and run it.
