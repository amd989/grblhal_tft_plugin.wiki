# Board Map and Wiring

## Why a separate board map

The stock `BOARD_MKS_DLC32_V2P0` map gives the LCD header pins to grblHAL: aux outputs, spindle enable on the LCD reset line, and an aux input on the LCD data/command line. With that map the display stays dark.

The plugin ships `boards/mks_dlc32_2_0_tft_map.h`, which leaves those pins to the display. Select it from `main/boards/my_machine_map.h`:

```c
#include "tft/boards/mks_dlc32_2_0_tft_map.h"
```

and use `#define BOARD_MY_MACHINE` in `my_machine.h`.

### Differences from the stock map

- The laser PWM stays on GPIO 32.
- No flood coolant output (it was on the backlight pin).
- No mist coolant output (the shift register bit is used by the beeper, see below).
- No second spindle and no UART1.
- The board has no spindle enable or direction output, so grblHAL's are parked on unwired shift register bits.

## J2 pin 4 (GPIO 4): toolsetter or cycle start

This pin is one or the other.

### Toolsetter

Add to `my_machine.h`:

```c
#define TOOLSETTER_ENABLE 1
```

Wire a normally open switch from J2 pin 4 to GND. The internal pull-up is used. Cycle start then has no pin.

- Check the input with `$pins`, and watch for `T` in the `Pn:` field of the status report while pressing the switch.
- Invert it with bit 1 (value 2) of `$6`. Turn its pull-up off with bit 1 of `$19`. Defaults for these come from `DEFAULT_TOOLSETTER_SIGNAL_INVERT` and `DEFAULT_TOOLSETTER_SIGNAL_DISABLE_PULLUP`.
- Bit 0 of both settings stays the touch plate probe.
- Do not use GPIO 0 (J2 SDA) for an input. It is a boot strapping pin.
- Without a free input, a toolsetter can also be wired in parallel with the touch plate on the probe input.

How the screen uses it is described in [[Jog and Probing]].

### Cycle start (default)

With nothing wired the pin idles high, which grblHAL reports as an active input (`Pn:S`). Send `$14=4` to invert it, so the idle pin reads inactive and a normally open button to GND works.

To make that the default after `$RST`, add to `my_machine.h`:

```c
#define DEFAULT_CONTROL_SIGNALS_INVERT_MASK SIGNALS_CYCLESTART_BIT
```

## Beeper

The DLC32 beeper sits on shift register output `I2SO(7)`. The plugin clicks it for `TFT_BEEP_MS` (20 ms) on each touch. Set `TFT_BEEP_ENABLE 0` to turn it off. The stock map used that output for mist coolant, so with the plugin map the board has no coolant outputs.

## Display and touch pins

Defaults for the TS35 on the DLC32:

| Signal | GPIO |
|---|---|
| MISO | 19 |
| MOSI | 23 |
| SCLK | 18 |
| TFT CS | 25 |
| TFT DC (RS) | 33 |
| TFT RST | 27 |
| Backlight | 5 |
| Touch CS | 26 |

All of them can be overridden, see [[Configuration]].
