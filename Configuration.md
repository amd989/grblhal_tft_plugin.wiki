# Configuration

Defaults for the MKS DLC32 v2.0/v2.1 with the MKS TS35 display live in `tft_config.h`. Override any of them by defining it in `main/my_machine.h`, for example:

```c
#define TFT_ROTATION 3          // 0-3
#define TFT_PROBE_THICKNESS 20.0f
#define TFT_DEBUG 1
```

## Build switches

| Define | Effect |
|---|---|
| `TFT_ENABLE` | Builds the plugin. Required. |
| `SDCARD_ENABLE` | Enables the Files and job screens. |
| `TOOLSETTER_ENABLE` | Toolsetter input on J2 pin 4 and the Tool setter panel. See [[Board Map and Wiring]]. |
| `WIFI_ENABLE` / `ETHERNET_ENABLE` | Shows network status on the main screen. See [[Network and WebUI]]. |

## Display

| Define | Default | Notes |
|---|---|---|
| `TFT_DISPLAY_WIDTH` | 480 | Landscape size as used by LVGL |
| `TFT_DISPLAY_HEIGHT` | 320 | |
| `TFT_ROTATION` | 1 | 0-3 |
| `USE_BOARD_V2_0` | 1 | v2.0/v2.1 backlight is active low |

`TFT_WIDTH` and `TFT_HEIGHT` in `User_Setup.h` are the panel's native portrait size, as TFT_eSPI expects. They are separate from the LVGL size above.

## LVGL

| Define | Default | Notes |
|---|---|---|
| `LVGL_BUFFER_SIZE` | `10 * 480` | Pixels, 10 rows |
| `LVGL_REFRESH_PERIOD` | 5 | ms |

## Features

| Define | Default | Notes |
|---|---|---|
| `TFT_BEEP_ENABLE` | 1 | Click on each touch |
| `TFT_BEEP_MS` | 20 | Click length, ms |
| `TFT_BEEP_PIN` | `I2SO(7)` | Shift register bit on the DLC32 |
| `TFT_DEBUG` | 0 | Logs touches, clicks and commands as `[MSG:TFT ...]` |

## Jog

| Define | Default | Notes |
|---|---|---|
| `TFT_JOG_FEED` | 1000 | X/Y jog feed, mm/min |
| `TFT_JOG_FEED_Z` | 300 | Z jog feed, mm/min |
| `TFT_SPINDLE_RPM` | 10000 | Speed for the Spindle button (`M3 S...`) |

## Probing

| Define | Default | Notes |
|---|---|---|
| `TFT_PROBE_THICKNESS` | 0.0 | Touch plate thickness, mm |
| `TFT_PROBE_DISTANCE` | 50.0 | How far down to search, mm |
| `TFT_PROBE_FEED` | 150 | Fast probe feed, mm/min |
| `TFT_PROBE_FEED_SLOW` | 25 | Slow probe feed, mm/min |
| `TFT_PROBE_RETRACT` | 5.0 | Lift above the plate afterwards, mm |

These apply to both the touch plate and the toolsetter. See [[Jog and Probing]].

## Pins

| Define | Default |
|---|---|
| `TFT_MISO_PIN` | 19 |
| `TFT_MOSI_PIN` | 23 |
| `TFT_SCLK_PIN` | 18 |
| `TFT_CS_PIN` | 25 |
| `TFT_DC_PIN` | 33 |
| `TFT_RST_PIN` | 27 |
| `TFT_BL_PIN` | 5 |
| `TOUCH_CS_PIN` | 26 |

## SPI and backlight

| Define | Default | Notes |
|---|---|---|
| `TFT_SPI_FREQUENCY` | 40000000 | Display writes, 40 MHz |
| `TFT_SPI_READ_FREQUENCY` | 20000000 | Display reads, 20 MHz |
| `TOUCH_SPI_FREQUENCY` | 2000000 | Touch, 2 MHz |
| `TFT_BL_PWM_CHANNEL` | 14 | LEDC channel |
| `TFT_BL_PWM_FREQ` | 1000 | Hz |
| `TFT_BL_PWM_BITS` | 10 | 0-1023 |

## Touch

| Define | Default | Notes |
|---|---|---|
| `TFT_TOUCH_MIRROR_X` | 0 | |
| `TFT_TOUCH_MIRROR_Y` | 0 | |
| `TFT_TOUCH_CAL_X0` | 3930 | Raw value at the left edge |
| `TFT_TOUCH_CAL_X1` | 196 | Raw value at the right edge |
| `TFT_TOUCH_CAL_Y0` | 160 | Raw value at the top edge |
| `TFT_TOUCH_CAL_Y1` | 3875 | Raw value at the bottom edge |
| `TFT_TOUCH_CAL_SWAP` | 1 | Raw axes swapped |

The calibration values are only used until one is saved with `$TFTCAL`. See [[Touch Calibration]].
