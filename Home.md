# grblHAL TFT Touchscreen Plugin

A touchscreen user interface for [grblHAL](https://github.com/grblHAL) on the ESP32, built on LVGL and TFT_eSPI. It is developed and tested on the MKS DLC32 v2.0/v2.1 with the MKS TS35 display.

## Features

- A layout built around Jog: status bar, five tabs, and an action bar with Hold, Home, Unlock and Reset, see [[Screen Layout]]
- Machine state with the alarm reason, work and machine position
- Jogging with diagonals and continuous jog, set work zero by tapping a position, go to zero, spindle on/off
- Z probe with a touch plate, tool length measurement on a toolsetter
- SD card file browser and job screen: progress, elapsed and remaining time, feed and spindle overrides, hold and stop
- Frame: trace the outline of a file's X/Y moves before running it
- Resume a job from a line, after a broken bit or a stop
- Tool changes (M6): the screen asks for the next tool, with `$341=3` measuring it on the toolsetter
- Six macro buttons, set with `$450`-`$455`
- CNC and laser: the same firmware adapts to laser mode (`$32=1`)
- Wi-Fi status in the status bar (struck through while down) and a badge while a PC talks to the machine
- Tools tab: brightness, touch beep, how risky actions are confirmed, touch calibration, network and version info
- Touch calibration (`$TFTCAL` or Settings), saved across resets, and a click on each touch

## Hardware

- ESP32 running the [grblHAL ESP32 driver](https://github.com/grblHAL/ESP32)
- ST7796 (or compatible) TFT display
- XPT2046 (or compatible) touch controller
- Recommended: MKS DLC32 v2.0/v2.1 with the MKS TS35

## Pages

**Getting started**

- [[Installation]]: add the plugin to the grblHAL ESP32 project and build it
- [[Board Map and Wiring]]: the DLC32 board map, toolsetter and cycle start input, beeper
- [[Configuration]]: every option you can override in `my_machine.h`

**Using the screen**

- [[Screen Layout]]: status bar, tabs, action bar, confirming risky actions
- [[Jog and Probing]]: jogging, work zero, Z probe, toolsetter
- [[Running Jobs]]: SD card files, the job screen, Frame, resume from line
- [[Tool Changes]]: M6 prompt and toolsetter measurement
- [[Macros]]
- [[Settings]]: the Tools tab, brightness (`$456`), touch beep (`$457`), confirm style (`$458`), calibration, info
- [[Laser Mode]]: Laser button, framing with the laser, settings to check
- [[Touch Calibration]]
- [[Network and WebUI]]

**Help**

- [[Troubleshooting]]
- [[Development]]: code layout, adding screens, grblHAL event handling

## License

GPL v3, same as grblHAL.

## Credits

- Based on the MKS DLC32 firmware TFT integration
- [LVGL](https://lvgl.io/) graphics library
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) display driver
