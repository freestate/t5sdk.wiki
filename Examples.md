# Examples

## hello_lvgl

Minimal LVGL application with:

- Hello World label
- Button
- Slider
- Text field
- On-screen keyboard
- Backlight control
- Automatic orientation

```sh
cd examples/hello_lvgl
idf.py set-target esp32p4
idf.py build flash monitor
```

## wifi_ntp

- ESP32-C6 Wi-Fi
- Background connection service
- NTP synchronization
- RTC integration
- LVGL status page

## camera_view

- Camera initialization
- Frame capture
- Direct frame-buffer rendering
- No LVGL dependency

## sd_files

- microSD FAT filesystem
- Internal LittleFS filesystem
- Card hot-plug
- Card detection and mount checks

## audio_loop

- Tone generation
- Microphone recording
- Blocking playback
- LVGL controls
- Worker task for blocking audio operations

## diagnostics

A full hardware POST and diagnostic application:

```sh
cd apps/diagnostics
idf.py set-target esp32p4
idf.py build flash monitor
```

The expected result on a fully equipped Tab5 is:

```text
OK 19 WARN 0 FAIL 0
```

With the Tab5 Keyboard installed:

```text
OK 20 WARN 0 FAIL 0
```
