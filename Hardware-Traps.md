# Hardware Traps

These issues have been found on real Tab5 hardware. Do not bypass these protections.

## C6 startup

Espressif esp_hosted must not initialize the ESP32-C6 before `app_main()`.

Required setting:

```text
CONFIG_ESP_HOSTED_AUTO_CALL_INIT_BEFORE_APP_MAIN=n
```

The C6 startup sequence is:

1. Set C6 reset low.
2. Enable the WLAN rail.
3. Wait for the configured settle period.
4. Enable SDIO pull-ups.
5. Start esp_hosted.

Do not reverse this sequence.

## P4 revision

ESP-IDF v5.5 builds ESP32-P4 revision 3.x and later by default. Tested Tab5 units use revision v1.3.

Use:

```text
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y
```

## Safe boot state

The IO expanders retain their outputs across a P4 reset.

Every boot must apply:

- Speaker amplifier off
- Camera reset asserted
- C6 powered off
- USB-A VBUS off
- EXT5V enabled
- Internal antenna selected

## I2C recovery

Do not call `i2c_master_bus_reset()` while another I2C transfer is in progress.

The board component serializes I2C transfers and bus recovery. A timed-out or stuck bus generates a bounded recovery sequence.

## IMU initialization

The BMI270 requires an approximately 8 KB Bosch configuration image after power-up.

Without the configuration image, accelerometer axes read zero.

## Touch reports

The ST7121 touch controller must be read as a complete 70-byte report.

Reading only the first coordinate slot leaves the controller's "coordinates ready" flag set and prevents lift detection.

## LCD reset

LCD reset must be pulsed low and then released as input with pull-up.

Do not actively drive `LCD_RST` high.

## Camera white balance

The stock automatic white balance tuning is known to produce blue image drift on ESP32-P4 revision v1.x.

t5sdk uses custom IPA tuning and manual or NVS-stored white balance.

## ESP-hosted memory

ESP-hosted DMA buffers must be placed in PSRAM:

```text
CONFIG_EH_HOST_PORT_DMA_PREFER_SPIRAM=y
```

## Landscape orientation

Tab5 landscape output is rotated by 180°:

```text
CONFIG_DISPLAY_LANDSCAPE_ROT180=y
```

## Keyboard presence

Detect Tab5 Keyboard presence using an I2C ACK at address `0x6D`, not the interrupt pin alone.
