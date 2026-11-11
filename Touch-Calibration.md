# Touch Calibration

If touches land off target, calibrate the screen.

1. Make sure the machine is idle or in alarm.
2. Tap **Calibrate touch** on the Tools tab (see [[Settings]]), or send `$TFTCAL`.
3. Hold each red cross until it turns green: four corners, then the center as a check.

The calibration is saved only if the center tap lands within 20 px. It is kept in the ESP32 NVS namespace `tft`, so `$RST` does not clear it. The screen gives up after 30 s without a touch.

## Making it the default for new boards

With `TFT_DEBUG 1`, the result is logged as:

```
[MSG:TFT cal x 3930..196 y 160..3875 swap 1 err 3]
```

Copy those numbers into `my_machine.h`:

```c
#define TFT_TOUCH_CAL_X0   3930
#define TFT_TOUCH_CAL_X1   196
#define TFT_TOUCH_CAL_Y0   160
#define TFT_TOUCH_CAL_Y1   3875
#define TFT_TOUCH_CAL_SWAP 1
```

These are used on any board that has no saved calibration. The defaults were measured on an MKS TS35; other panels may differ.
