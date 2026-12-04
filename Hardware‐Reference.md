# M5Stack Tab5 Hardware Reference

Verified against an ESP32-P4 revision v1.3 Tab5 using ESP-IDF v5.5.6.

## Internal I2C bus

- SDA: GPIO31
- SCL: GPIO32
- Normal speed: 400 kHz
- Touch speed: 100 kHz

Scanned devices:

| Address | Device |
|---|---|
| `0x10` | ES8388 audio DAC |
| `0x28` | Unidentified device |
| `0x32` | RX8130CE RTC |
| `0x36` | SC202CS camera sensor |
| `0x40` | ES7210 microphone ADC |
| `0x41` | INA226 power monitor |
| `0x43` | PI4IOE5V6408 expander |
| `0x44` | PI4IOE5V6408 expander |
| `0x55` | ST7121 touch controller |
| `0x68` | BMI270 IMU |
| `0x6D` | Tab5 Keyboard accessory |

## Display

- Native panel resolution: 720×1280
- SDK landscape resolution: 1280×720
- MIPI-DSI
- Backlight PWM: GPIO22
- LCD reset: E1.P4
- Landscape orientation requires `CONFIG_DISPLAY_LANDSCAPE_ROT180=y`

## Touch

- Controller: ST7121
- Interrupt: GPIO23
- Reset: touch expander E1.P5

## Audio

- MCLK: GPIO30
- BCLK: GPIO27
- WS: GPIO29
- Playback data: GPIO26
- Microphone data: GPIO28
- Speaker enable: E1.P1

## Camera

- Interface: MIPI-CSI
- Resolution: 1280×720
- Format: RAW8 converted to RGB565
- Reset: E1.P6
- Sensor: SC202CS

## ESP32-C6

- SDIO2 D0-D3: GPIO11, GPIO10, GPIO9, GPIO8
- CMD: GPIO13
- Clock: GPIO12
- Reset/enable: GPIO15
- WLAN power: E2.P0

The ESP32-C6 must be powered before SDIO pull-ups or reset are asserted.

## microSD

- DAT0: GPIO39
- DAT1: GPIO40
- DAT2: GPIO41
- DAT3: GPIO42
- Clock: GPIO43
- Command: GPIO44

## USB and expansion

- USB-C: flashing, serial and power
- USB-A host: GPIO-controlled 5V output
- Grove: GPIO53, GPIO54
- Tab5 Keyboard: separate I2C bus on GPIO0/GPIO1
- M5-Bus: rear 30-pin header
- RS-485: GPIO20, GPIO21 and GPIO34

For complete verification status and untested points, see [Hardware Traps](Hardware-Traps).