# Macros

**Macros** on the main screen has six buttons, set by settings `$450` to `$455`. Each setting is a label followed by G-code lines, separated by `|`:

```
$451=Park|G53 G0 Z-1|G28
$455=Dust on|M64 P0
```

- Each line runs once the previous one has finished. A stop, reset or alarm drops the rest.
- At most 8 lines run, and a setting holds at most 80 characters.
- An empty setting hides its button.
- Set them from any console (WebUI, CNCjs, serial). The screen picks up changes by itself.

## Defaults

The defaults come from `TFT_MACRO_1` to `TFT_MACRO_6` in `tft_config.h` (see [[Configuration]]):

| Button | Setting | Default |
|---|---|---|
| 1 | `$450` | `Safe Z\|G53 G0 Z-1` |
| 2 | `$451` | `Park\|G53 G0 Z-1\|G28` |
| 3 | `$452` | `Change pos\|G53 G0 Z-1\|G30` |
| 4 | `$453` | `Save park\|G28.1` |
| 5 | `$454` | `Save change\|G30.1` |
| 6 | `$455` | empty, hidden |

Save the park and change positions once (jog there, then **Save park** / **Save change**) before using **Park** and **Change pos**. Until then G28 and G30 go to machine 0,0,0.

`G53 G0 Z-1` assumes the Z home position is at or below machine Z-1.
