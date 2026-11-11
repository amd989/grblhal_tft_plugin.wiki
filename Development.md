# Development

## Code layout

```
main/tft/
├── tft_plugin.c           # Plugin entry point and event handlers
├── tft_my_plugin.c        # my_plugin_init() hook, calls tft_plugin_init()
├── tft_plugin.cmake       # Build glue, included from 3rdParty.cmake
├── tft_config.h           # Pins and settings (defaults, override in my_machine.h)
├── arduino_compat.h       # Arduino API shim for TFT_eSPI on ESP-IDF
├── arduino_spi.cpp        # SPIClass on the ESP-IDF spi_master driver
├── boards/                # Board maps that keep the LCD pins free
├── tft_interface.c/.h     # Communication with grblHAL
├── tft_sd.c/.h            # SD card listing, job file access, Frame, resume from line
├── tft_macros.c/.h        # $450-$455 macro settings and runner
├── tft_settings.c/.h      # $456-$457 brightness and touch beep settings
├── tft_gcode.c/.h         # G-code reading for Frame and resume (pure, tested)
├── tft_logic.c/.h         # Helpers and command lines behind the screens (pure, tested)
├── tft_driver.cpp/.h      # TFT_eSPI wrapper
├── tft_touch.cpp/.h       # XPT2046 touch and calibration
├── lvgl_init.cpp/.h       # LVGL initialization
├── ui_state.c/.h          # Cached machine state for the UI
├── ui_screen_manager.c/.h # Screen registration and switching
├── ui_widgets.c/.h        # Reusable LVGL widgets
├── screens/               # main, jog, files, job, macros, settings, calibrate
├── test/                  # Logic tests that run on a PC
└── lib/                   # LVGL v6.1.2 and TFT_eSPI submodules
```

TFT_eSPI is an Arduino library. `arduino_compat.h` and `arduino_spi.cpp` provide just enough of the Arduino API on top of ESP-IDF for it to build without the Arduino core.

The UI runs in its own FreeRTOS task on core 0 (core 1 is left for motion), with an 8 KB stack.

## Sending commands from the UI

```c
#include "tft_interface.h"

void on_home_button_click(void) {
    tft_send_command("$H\n");
}

void on_jog_x_plus(void) {
    tft_jog_axis(X_AXIS, 10.0, 1000.0);
}
```

Commands are queued and handed to grblHAL when it can take them. A command not accepted within 1 second is dropped. With `TFT_DEBUG` on, each step is logged (see [[Troubleshooting]]).

## grblHAL events

The plugin hooks grblHAL events such as state changes, realtime reports, program completion, probing and homing, and updates the cached UI state from them.

Always chain to the previous handler, so other plugins keep working:

```c
static on_state_change_ptr on_state_change;  // previous handler

static void my_state_handler(sys_state_t state)
{
    // your code here

    if(on_state_change)
        on_state_change(state);
}

void tft_plugin_init(void)
{
    on_state_change = grbl.on_state_change;
    grbl.on_state_change = my_state_handler;
}
```

## Adding a screen

Each screen registers a set of lifecycle callbacks with the screen manager. `screens/screen_main.c` is a good template.

1. Add an ID for it to `ui_screen_t` in `ui_state.h`.
2. Create `screens/screen_myfeature.c` and `.h`, and add the `.c` to the source list in `tft_plugin.cmake`.
3. Implement the callbacks and a register function:

   ```c
   static void screen_create(lv_obj_t *parent)
   {
       // create LVGL widgets on parent (called once, on first show)
   }

   static void screen_show(void)
   {
       // screen became active
   }

   static void screen_update(void)
   {
       // called periodically: refresh widgets from ui_state
   }

   void screen_myfeature_register(void)
   {
       ui_screen_callbacks_t callbacks = {
           .create  = screen_create,
           .show    = screen_show,
           .hide    = NULL,
           .update  = screen_update,
           .destroy = NULL
       };

       ui_screen_manager_register(SCREEN_MYFEATURE, &callbacks);
   }
   ```

4. Call `screen_myfeature_register()` next to the others in `tft_plugin.c`.
5. Open it from a button on an existing screen with `ui_screen_manager_show(SCREEN_MYFEATURE)`. `ui_screen_manager_go_back()` returns to the previous one.

Use the helpers in `ui_widgets.c` for buttons and labels so the look stays consistent. `ui_widget_set_text()` only redraws a label when its text changes.

## Tests

Logic that does not need the board lives in two files with no grblHAL, LVGL or FreeRTOS calls:

- `tft_gcode.c`: reading G-code for Frame (X/Y extents, arcs) and resume from line (modal state, line counting like grblHAL's file streamer, the restore lines).
- `tft_logic.c`: the SD card listing order, macro parsing, splitting `|` lines into chained steps, job progress and time left, the tool change text, and the command lines for Probe Z, Frame, the laser and the toolsetter.

The firmware passes in the machine state they need (positions, settings, flags), so they build on a PC. Run the tests from the repository root with gcc or clang (`CC=clang` to pick it):

```sh
./test/run.sh
```

GitHub Actions runs them on every push (`.github/workflows/tests.yml`).

- `test/harness.h` is a small assert harness: `TEST(name)`, `CHECK`, `CHECK_STR`, `CHECK_INT`, `CHECK_FLOAT`, then list the test in its file's suite.
- `test/fixtures/` holds a resume file written by the firmware on a real machine and the file it came from. The tests check the same output byte for byte, fed in large chunks, small ones and one byte at a time.

When you add logic that can run without the board, put it in one of these files (or a new pure one, added to `test/run.sh`) and test it there. Keep grblHAL, LVGL and file calls in the callers.
