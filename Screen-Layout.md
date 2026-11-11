# Screen Layout

The screen is built around Jog. Three areas stay in place on every screen:

```
+----------------------------------------------------------+
| [Idle]  reason, position or IP           (S) [PC] [WiFi] |  status bar
+------+-------------------------------------------+-------+
| Jog  |                                           | Hold  |
| Files|                                           |       |
| Probe|        the selected tab                   | Home  |
|Macros|                                           |Unlock |
| Tools|                                           | Reset |
+------+-------------------------------------------+-------+
  tabs                                              action bar
```

## Status bar

- **State pill:** Idle, Run, Jog, Hold, Alarm and so on, colored by how urgent it is.
- **Middle text:** the reason when there is one, for example the alarm, `Door open, close it and Resume`, `Feed hold, Resume to continue` or the tool change prompt. Otherwise the IP address on Jog (which shows its own position) and the X/Y/Z position on the other tabs.
- **Spindle badge:** shown while the spindle runs. Tap it to stop the spindle. Hidden in laser mode and on the job screen.
- **Host badge** (a small monitor): a PC is talking to the machine. See [[Network and WebUI]].
- **Wi-Fi symbol:** white while connected, gray and struck through while down, hidden in builds without networking.

## Tabs

| Tab | What it holds |
|---|---|
| **Jog** | Position, jog pad, step size, zero and go to zero. See [[Jog and Probing]]. |
| **Files** | SD card files, Frame, resume from line. See [[Running Jobs]]. |
| **Probe** | Touch plate and tool setter. See [[Jog and Probing]]. |
| **Macros** | Six buttons set with `$450`-`$455`. See [[Macros]]. |
| **Tools** | Spindle, brightness, beep, confirm style, calibration, info. See [[Settings]]. |

The job screen takes the whole area while a job runs. It opens by itself when a job starts, also from a host, and **Done** returns to Jog.

## Action bar

- **Hold / Resume:** the largest button. Green **Resume** while held, orange in a tool change.
- **Home:** runs the homing cycle (`$H`).
- **Unlock:** clears an alarm (`$X`). Orange while in alarm.
- **Reset:** soft reset. Needs a confirmation, see below.

The action bar is hidden on Files, which uses the full width for the list, and on the job screen, which has its own Hold and Stop.

## Confirming risky actions

Spindle on, Stop and Reset need a confirmation. `$458` picks how, also from the Tools tab:

- **Tap twice** (`$458=0`, default): the first tap turns the button orange with `Sure?`. Tap again within 3 s.
- **Hold 1 s** (`$458=1`): a bar fills while you hold, and the action runs when it is full.

Turning the spindle off is never confirmed.
