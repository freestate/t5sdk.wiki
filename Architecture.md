# Architecture

```text
your application
       |
tab5 / tab5_lvgl
       |
device components
board
       |
ESP-IDF 5.5
```

## SDK layers

### Board layer

`board` owns:

- The internal I2C bus
- IO expanders
- Power rails
- Reset lines
- ESP32-C6 power sequencing
- INA226 power monitoring
- RTC access
- Shared SDMMC locking

### Device components

- `display`: MIPI-DSI panel and frame buffers
- `touch`: ST7121 touch controller
- `kbd`: Tab5 Keyboard accessory
- `imu`: BMI270 accelerometer
- `audio`: ES8388 and ES7210
- `camera`: SC202CS through esp_video
- `net`: ESP32-C6 Wi-Fi
- `systime`: RTC, system clock and NTP
- `storage`: microSD, LittleFS and NVS

### Convenience components

- `tab5` performs board bring-up in the verified order.
- `tab5_lvgl` provides LVGL 9 integration and input handling.

## Bring-up order

1. Configure ESP32-C6 SDIO pins safely.
2. Initialize and recover the I2C bus.
3. Apply the board safe state.
4. Reset the display and touch controller.
5. Initialize the display.
6. Initialize touch, IMU, keyboard and system time.
7. Wi-Fi, audio and camera start only when their components are used.

## Threading rules

- LVGL runs in a dedicated task.
- Use `tab5_lvgl_lock()` and `tab5_lvgl_unlock()` when modifying LVGL objects from another task.
- `touch_read()`, `imu_orientation_update()`, `camera_grab()` and `kbd_read()` are single-consumer APIs.
- Board I2C operations and recoveries are mutually exclusive.
- Net callbacks run in the network service task and must remain short.
- Storage changes to the shared SDMMC slots are serialized by `board_sdmmc_lock()`.

## Bounded operations

The SDK avoids indefinite waits:

- I2C operations have configurable timeouts.
- Camera grabs accept a timeout.
- NTP synchronization accepts a timeout.
- LVGL locking supports a timeout; `-1` means wait indefinitely.

See [Hardware Traps](Hardware-Traps) before changing board initialization or adding new hardware.
