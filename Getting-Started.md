# Getting Started

## Requirements

- M5Stack Tab5
- USB-C data cable
- Linux, macOS or Windows
- ESP-IDF v5.5, preferably v5.5.6
- Internet access for first-build dependencies

## Install ESP-IDF

Follow the Espressif ESP32-P4 getting-started guide for v5.5.

After installation:

```sh
. ~/esp/esp-idf/export.sh
idf.py --version
```

Install the ESP32-P4 toolchain:

```sh
./install.sh esp32p4
```

## Clone t5sdk

```sh
git clone https://github.com/freestate/t5sdk.git
cd t5sdk
```

## Build the LVGL example

Connect the Tab5 through USB-C:

```sh
cd examples/hello_lvgl
idf.py set-target esp32p4
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

On macOS, replace `/dev/ttyACM0` with the detected `cu.usbmodem…` port.

The example demonstrates:

- Touch input
- Tab5 Keyboard input
- LVGL buttons and sliders
- An on-screen keyboard
- Automatic landscape/portrait rotation
- Backlight control

## Create an application

```text
my_app/
├── CMakeLists.txt
├── sdkconfig.defaults
└── main/
    ├── CMakeLists.txt
    └── main.c
```

Set the SDK location:

```sh
export T5SDK_PATH=/path/to/t5sdk
```

**`my_app/CMakeLists.txt`**

```cmake
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED ENV{T5SDK_PATH})
    message(FATAL_ERROR "Set T5SDK_PATH to your t5sdk checkout")
endif()

set(SDK "$ENV{T5SDK_PATH}/components")

set(EXTRA_COMPONENT_DIRS
    ${SDK}/board
    ${SDK}/display
    ${SDK}/touch
    ${SDK}/imu
    ${SDK}/kbd
    ${SDK}/systime
    ${SDK}/tab5
    ${SDK}/tab5_lvgl
)

set(COMPONENTS main)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(my_app)
```

**`my_app/main/CMakeLists.txt`**

```cmake
idf_component_register(
    SRCS "main.c"
    PRIV_REQUIRES tab5 tab5_lvgl
)
```

**`my_app/main/main.c`**

```c
#include "tab5.h"
#include "tab5_lvgl.h"

void app_main(void)
{
    ESP_ERROR_CHECK(tab5_init(NULL));
    ESP_ERROR_CHECK(tab5_lvgl_start(NULL));

    tab5_lvgl_lock(-1);

    lv_obj_t *label = lv_label_create(lv_screen_active());
    lv_label_set_text(label, "Hello from my app");
    lv_obj_center(label);

    tab5_lvgl_unlock();
}
```

## Important rules

- Call `tab5_init()` or `board_c6_early_pins()` before starting any other Tab5 subsystem.
- Add only the SDK components your application uses.
- Copy the required `sdkconfig.defaults` settings from the relevant example.
- Wrap LVGL calls made outside the LVGL task with `tab5_lvgl_lock()` and `tab5_lvgl_unlock()`.
- Use `tab5_init(NULL)` to obtain the SDK defaults.

## Troubleshooting

| Problem | Resolution |
|---|---|
| No serial port | Use a data cable and try another USB port |
| P4 revision flashing error | Copy `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` into `sdkconfig.defaults` |
| Restart loop or out-of-memory error | Verify flash and PSRAM settings |
| SDK settings not taking effect | Delete `sdkconfig` and rebuild |
| Wi-Fi does not connect | Review the esp_hosted settings in [Hardware Traps](Hardware-Traps) |
| Build error after target changes | Run `idf.py fullclean`, then rebuild |
