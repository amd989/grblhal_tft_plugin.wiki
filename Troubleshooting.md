# Troubleshooting

## Plugin missing from `$I`

- Check `TFT_ENABLE` is defined as 1 in `my_machine.h`.
- Check `3rdParty.cmake` exists in the project root and includes `main/tft/tft_plugin.cmake`.
- If you have your own `main/my_plugin.c`, make sure it calls `tft_plugin_init()`.
- Check the submodule is initialized: `git submodule status`.

## `lvgl.h` or `TFT_eSPI.h` not found

Run `git submodule update --init --recursive` inside `main/tft`.

## Build fails after enabling Wi-Fi

The driver's `platformio.ini` defines `NETWORK_STA_HOSTNAME` unquoted. Comment that line out or quote the value. See [[Network and WebUI]].

## Screen stays white or black

Check you are on `BOARD_MY_MACHINE` with the plugin's TFT map, not `BOARD_MKS_DLC32_V2P0`. The stock map uses the LCD pins for other things. See [[Board Map and Wiring]].

## Display shows garbage

- Check the SPI pins (see [[Configuration]]).
- Check `TFT_WIDTH` and `TFT_HEIGHT` in `User_Setup.h` (native portrait size).
- Check `TFT_ROTATION`.

## Touches land off target

Run `$TFTCAL`. See [[Touch Calibration]].

## Touch or buttons do nothing

Add `#define TFT_DEBUG 1` to `my_machine.h`. Touches, button clicks and commands are then printed on the serial port as `[MSG:TFT ...]` lines:

```
[MSG:TFT touch down raw x=176 y=283]
[MSG:TFT btn unlock clicked]
[MSG:TFT cmd queued: $X]
[MSG:TFT cmd accepted: $X]
```

- No `touch down` lines: check the touch CS pin and SPI wiring.
- Touches but no `btn` lines: calibrate.
- `cmd queued` but no `cmd accepted`: see below.

grblHAL runs commands from the screen silently (no `ok`/`error` reply). A command it cannot take within 1 second (busy, or in Hold) is dropped and logged as `cmd expired`.

## Host cannot send G-code during a job

Expected. While a job runs from the SD card, grblHAL only accepts real-time commands from the serial port. See [[Running Jobs]].

## Cycle start always active (`Pn:S`)

The unwired J2 pin 4 idles high. Send `$14=4`. See [[Board Map and Wiring]].

## WebUI pages return 400 Bad Request

`$326` (HTTP) and `$327` (websocket) are on the same port. Set `$327=81`.
