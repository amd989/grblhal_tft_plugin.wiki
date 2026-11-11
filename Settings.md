# Settings

The **Tools** tab holds the spindle button and the screen settings.

## Spindle

**Spindle on** starts the spindle at `TFT_SPINDLE_RPM` after a confirmation (see [[Screen Layout]]). While it runs, one tap stops it, as does the spindle badge in the status bar. In laser mode this is a **Laser test** button instead, see [[Laser Mode]].

## Brightness

**-** and **+** set the backlight in 10% steps, from 10% to 100%. It never goes below 10%, so the screen stays readable.

## Toggles

- **Touch beep on / off:** a click on each touch. Builds made with `TFT_BEEP_ENABLE 0` have no beep code.
- **Confirm: tap twice / hold 1 s:** how spindle on, Stop and Reset are confirmed (`$458`).
- **Show work pos / machine pos:** which position Jog and the status bar show.

## Calibrate touch

Opens the same touch calibration as `$TFTCAL`, see [[Touch Calibration]]. Only while the machine is idle or in alarm, as saving the calibration to flash pauses both cores.

## Info

- Network: the hostname (reachable as `<hostname>.local`), Wi-Fi or Ethernet, and the IP address
- grblHAL version and build, TFT plugin version
- Screen memory: how much of the LVGL memory pool is in use (the same numbers as `$TFTMEM`)

## The settings behind it

These are grblHAL settings, so you can also set them from any console (WebUI, CNCjs, serial), they appear in `$$`, and each board keeps its own:

| Setting | Values | Default |
|---|---|---|
| `$456` | brightness, 10 to 100 (percent) | `TFT_BRIGHTNESS`, 100 |
| `$457` | touch beep, 0 or 1 | 1 if `TFT_BEEP_ENABLE` |
| `$458` | confirm by: 0 tapping twice, 1 holding 1 s | `TFT_CONFIRM_HOLD`, 0 |

```
$456=60
$457=0
$458=1
```

The screen picks up a change from a console by itself. `$RST=&` restores the defaults from [[Configuration]].

They are stored apart from the macros (`$450`-`$455`), so updating from a build without them keeps saved macros.
