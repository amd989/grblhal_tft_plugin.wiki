# Running Jobs

Needs `SDCARD_ENABLE` in `my_machine.h`.

## Files tab

The **Files** tab lists folders and G-code files: `.nc`, `.ngc`, `.gcode`, `.tap`, `.txt` and the other extensions grblHAL's `$F` accepts.

- Hidden files are left out.
- Names longer than 40 characters are left out. grblHAL cannot run them.
- Opening the tab mounts the card, so a card inserted after boot works too.
- The action bar is hidden here to give the list the full width.

## Starting a job

Tap a file. A panel opens with **Cancel**, **Frame**, **From line** and **Start**. **Start** runs it with `$F=<path>` from the current work zero. The machine must be idle.

## Frame

**Frame** on the confirm panel traces the outline of the file before you run it.

It reads the file for the X/Y extent of its moves and jogs around that rectangle at the current Z. **Raise Z first.**

- Absolute and relative moves, mm and inch are handled.
- Arcs count at their true extent.
- G53, G92, G10, G28/G30 and probing lines are left out.

While it moves, **Cancel** turns into a red **Stop** that cancels the rest of the trace. In laser mode Frame can trace with the laser on at low power, see [[Laser Mode]].

## Resume from line

**From line** on the confirm panel restarts a file partway through, for example after a broken bit or a stop. Z must be homed.

1. It suggests the line that was moving when the last run of that file stopped (the job screen's line; in an arc it may be the line before).
2. Adjust it with -100 / -10 / -1 / +1 / +10 / +100. Hold a button to repeat. Go back a few lines to recut a little before the break.
3. Tap **Start**.

Start reads the file up to that line for the modal state (units, G90/G91, work offset G54-G59.3, plane, feed, spindle and speed, coolant) and the position. It then writes `TFT_RESUME_FILE` (`/tft_resume.nc`) to the card, which:

1. goes up to the Z home position (G53),
2. moves over the start point,
3. turns the spindle on and dwells `TFT_RESUME_DWELL` s,
4. goes down to `TFT_RESUME_CLEARANCE` mm above the cut,
5. goes to the cut at the file's plunge feed (the feed of its last Z-only G1, else its feed),
6. continues with the file from that line.

It runs that copy. The job screen shows the original name and line numbers.

**Limits:** tool changes, G92 offsets and G43 tool offsets before the line are not replayed, and a file with relative moves (G91) is taken to have started at work zero. Set work zero and the tool length as they were before resuming.

`examples/tft-test-resume.nc` tries it in the air: five squares with absolute moves and the spindle off. Set work zero well above the bed, run it, stop it partway, and resume it.

## Job screen

The job screen opens by itself whenever a job starts, including one started from a host. It shows:

- A progress bar along the top, the file name, current line, elapsed time and, after 15 s and 1%, the remaining time extrapolated from the bytes done so far
- Feed and spindle override rows: **-** 10%, tap the value for 100%, **+** 10%
- A large **Hold / Resume** button, which becomes **Done** when the job ends and returns to Jog
- **Stop** (confirmed, see [[Screen Layout]]): motion ramps down, spindle and coolant turn off, the job ends and the position is kept

The screen tells a finished job from a stopped one. An M6 in the file pauses the job for a tool change, see [[Tool Changes]].

## Running alongside a host

While a job runs, grblHAL ignores everything from the serial port except real-time commands (`?`, `!`, `~` and overrides). A host like CNCjs can watch, hold and resume, but not send G-code.

## A safe first job

`examples/tft-test-air.nc` in the plugin repo cuts air: ten 20 mm squares in X/Y with relative moves and the spindle off. Copy it to the SD card, jog to the middle of the bed, raise Z, and run it.
