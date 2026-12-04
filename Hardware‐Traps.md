# Hardware Traps

These issues have been found on real Tab5 hardware. Do not bypass these protections.

## C6 startup

Espressif esp_hosted must not initialize the ESP32-C6 before `app_main()`.

Required setting:

```text
CONFIG_ESP_HOSTED_AUTO_CALL_INIT_BEFORE_APP_MAIN=n