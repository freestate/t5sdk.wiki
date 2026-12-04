# t5sdk — Tab5 SDK

A hardware-verified SDK for building ESP-IDF applications on the M5Stack Tab5:

- ESP32-P4 plus ESP32-C6
- 1280×720 MIPI-DSI touch display
- 16 MB flash and 32 MB PSRAM
- Camera, audio, keyboard, IMU, Wi-Fi, microSD, RTC and storage
- LVGL 9 integration
- Diagnostics and hardware self-test application

> **Status:** In development for ESP-IDF v5.5. The SDK is tested with v5.5.6 and ESP32-P4 revision v1.3.

## Start here

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [API Index](API-Index)
- [Hardware Reference](Hardware-Reference)
- [Hardware Traps](Hardware-Traps)
- [Diagnostics App](Diagnostics)
- [Examples](Examples)
- [Contributing](Contributing)
- [License](License)

## Quick start

```sh
. $IDF_PATH/export.sh
cd examples/hello_lvgl
idf.py set-target esp32p4
idf.py build flash monitor
```

## First application

```c
#include "tab5.h"
#include "tab5_lvgl.h"

void app_main(void)
{
    ESP_ERROR_CHECK(tab5_init(NULL));
    ESP_ERROR_CHECK(tab5_lvgl_start(NULL));

    tab5_lvgl_lock(-1);
    lv_obj_t *label = lv_label_create(lv_screen_active());
    lv_label_set_text(label, "Hello Tab5");
    lv_obj_center(label);
    tab5_lvgl_unlock();
}
```

`tab5_init()` must be the first board-initialization call in `app_main`.
