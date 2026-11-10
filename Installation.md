# Installation

These steps add the plugin to the [grblHAL ESP32 driver](https://github.com/grblHAL/ESP32) for an MKS DLC32 v2.0/v2.1. Paths are relative to the root of the ESP32 project (the folder with `platformio.ini`).

## 1. Add the plugin as a submodule

```bash
cd main
git submodule add https://github.com/amd989/grblhal_tft_plugin.git tft
git submodule update --init --recursive
```

The `--recursive` part matters: LVGL and TFT_eSPI are submodules of the plugin.

## 2. Hook it into the build

Create `3rdParty.cmake` in the project root:

```cmake
include(${CMAKE_CURRENT_LIST_DIR}/main/tft/tft_plugin.cmake)
```

The driver's `main/CMakeLists.txt` already includes this file if it exists. `tft_plugin.cmake` adds the plugin, LVGL and TFT_eSPI sources and takes over grblHAL's `my_plugin_init()` hook, so neither the driver nor the core needs editing.

If you already have your own `main/my_plugin.c`, the hook is left alone. Call `tft_plugin_init()` from your `my_plugin_init()` instead.

## 3. Select the board map

The stock `BOARD_MKS_DLC32_V2P0` map gives the LCD header pins to grblHAL, which keeps the display dark. Create `main/boards/my_machine_map.h`:

```c
#include "tft/boards/mks_dlc32_2_0_tft_map.h"
```

See [[Board Map and Wiring]] for what this map changes and how to wire a toolsetter or cycle start button.

## 4. Enable the plugin

Edit `main/my_machine.h`:

```c
#define BOARD_MY_MACHINE
#define TFT_ENABLE 1
#define SDCARD_ENABLE 1     // optional, for the Files and job screens
```

The build stops with an error if `TFT_ENABLE` is used with the stock `BOARD_MKS_DLC32_V2P0` map.

Pin and display settings default to the DLC32 + TS35 values. See [[Configuration]] to change them.

## 5. Build and flash

```bash
pio run
pio run -t upload && pio device monitor
```

## 6. Check that it loaded

1. On boot the serial port prints `[TFT Plugin initialized]`.
2. Send `$I`. The list should include `[PLUGIN:TFT UI v0.2]`.
3. The display shows the boot screen, then the main screen after about 2 seconds.
4. Each touch clicks the beeper, and the coordinates update as the machine moves.

If touches land in the wrong place, run [[Touch Calibration]]. For anything else, see [[Troubleshooting]].
