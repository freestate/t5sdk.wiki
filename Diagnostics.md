# Diagnostics App

The diagnostics app verifies the Tab5 board and its optional peripherals.

## Build and flash

```sh
cd apps/diagnostics
idf.py set-target esp32p4
idf.py build flash monitor
```

Flashing replaces whatever app was on the Tab5. Flash your own app again afterwards.

## Categories

- Core
- Board
- Display
- IMU
- Audio
- Camera
- ESP32-C6
- Removable hardware

## Test actions

- Tone, record and playback
- Camera live view
- Camera white-balance calibration
- Wi-Fi connection
- microSD speed test
- microSD mount and unmount
- Backlight adjustment
- I2C bus recovery
- On-screen keyboard

## Debug console

Enable `CONFIG_T5SDK_DEBUG_CONSOLE`, then use `tools/tab5_console.py`.

Commands include:

- `items`
- `show`
- `act`
- `tap`
- `tasks`
