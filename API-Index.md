# API Index

The C headers are the source of truth. Component README files document initialization, threading and caveats.

## Task shortcuts

| Task | Component | Primary functions |
|---|---|---|
| Board bring-up | `tab5` | `tab5_init()` |
| LVGL UI | `tab5_lvgl` | `tab5_lvgl_start()`, `tab5_lvgl_lock()` |
| Raw display | `display` | `display_info()`, `display_flip()`, `display_blit()` |
| Touch | `touch` | `touch_read()` |
| Keyboard | `kbd` | `kbd_read()`, `kbd_present()` |
| Orientation | `imu` | `imu_orientation_update()`, `imu_read_mg()` |
| Audio | `audio` | `audio_init()`, `audio_read()`, `audio_write()` |
| Camera | `camera` | `camera_init()`, `camera_start()`, `camera_grab()` |
| Wi-Fi | `net` | `net_service_start()`, `net_connect()` |
| Time | `systime` | `systime_init()`, `systime_sync_ntp()` |
| Storage | `storage` | `storage_sd_mount()`, `storage_flash_mount()` |
| I2C and rails | `board` | `board_i2c_*()`, `board_rail_set()` |

## Components

| Component | Header | Purpose |
|---|---|---|
| `tab5` | `components/tab5/include/tab5.h` | Complete board bring-up |
| `tab5_lvgl` | `components/tab5_lvgl/include/tab5_lvgl.h` | LVGL 9 port |
| `board` | `components/board/include/board.h` | I2C, expanders, rails, C6, RTC |
| `display` | `components/display/include/display.h` | MIPI-DSI and frame buffers |
| `touch` | `components/touch/include/touch.h` | Touch input |
| `kbd` | `components/kbd/include/kbd.h` | Keyboard accessory |
| `imu` | `components/imu/include/imu.h` | IMU and autorotate |
| `audio` | `components/audio/include/audio.h` | Playback and recording |
| `camera` | `components/camera/include/camera.h` | Camera frames |
| `net` | `components/net/include/net.h` | Wi-Fi |
| `systime` | `components/systime/include/systime.h` | RTC and NTP |
| `storage` | `components/storage/include/storage.h` | microSD, LittleFS and NVS |

The API is not frozen. Component names and header namespaces may change before the first release.
