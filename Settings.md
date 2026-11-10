# Settings

The gear button at the top right of the main screen opens **Settings**.

## Brightness

Drag the slider to set the screen backlight, from 10% to 100%. The screen follows while you drag, and the value is saved when you let go. It never goes below 10%, so the screen stays readable.

## Touch beep

**On** clicks the beeper on each touch, **Off** keeps touches silent. Builds made with `TFT_BEEP_ENABLE 0` have no beep code, and the screen says so.

## Calibrate

Opens the same touch calibration as `$TFTCAL`, see [[Touch Calibration]]. Only while the machine is idle or in alarm, as saving the calibration to flash pauses both cores.

## Info

- Network: the hostname (reachable as `<hostname>.local`), Wi-Fi or Ethernet, and the IP address
- grblHAL version and build, TFT plugin version
- Screen memory: how much of the LVGL memory pool is in use (the same numbers as `$TFTMEM`)

## The settings behind it

Brightness and beep are grblHAL settings, so you can also set them from any console (WebUI, CNCjs, serial), they appear in `$$`, and each board keeps its own:

| Setting | Values | Default |
|---|---|---|
| `$456` | brightness, 10 to 100 (percent) | `TFT_BRIGHTNESS`, 100 |
| `$457` | touch beep, 0 or 1 | 1 if `TFT_BEEP_ENABLE` |

```
$456=60
$457=0
```

The screen picks up a change from a console by itself. `$RST=&` restores the defaults from [[Configuration]].

They are stored apart from the macros (`$450`-`$455`), so updating from a build without them keeps saved macros.
