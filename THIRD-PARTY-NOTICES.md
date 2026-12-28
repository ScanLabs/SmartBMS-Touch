# Third-party notices – SmartBMS Touch (SSBdE32-CYD)

The SmartBMS Touch firmware is built with the components below. Each one remains under its own licence;
the full licence texts are available at the links.

| Component | Author | Licence |
|---|---|---|
| Arduino core for ESP32 | Espressif Systems | LGPL-2.1 (Arduino core) – https://github.com/espressif/arduino-esp32 |
| ESP-IDF, FreeRTOS, lwIP, Mbed TLS (inside the core) | Espressif Systems and others | Apache-2.0 / MIT / BSD – https://github.com/espressif/esp-idf |
| NimBLE-Arduino | h2zero | Apache-2.0 – https://github.com/h2zero/NimBLE-Arduino |
| LVGL | LVGL LLC | MIT – https://github.com/lvgl/lvgl |
| TFT_eSPI | Bodmer | FreeBSD, with MIT and other parts – https://github.com/Bodmer/TFT_eSPI |
| LVGL_CYD (adapted) | see its repository | see its repository |
| QR Code generator (QR of the access point) | Project Nayuki | MIT – https://github.com/nayuki/QR-Code-generator |
| ArduinoJson | Benoît Blanchon | MIT – https://github.com/bblanchon/ArduinoJson |
| PubSubClient | Nick O'Leary | MIT – https://github.com/knolleary/pubsubclient |
| ESP Web Tools (browser installer page) | Nabu Casa / ESPHome | Apache-2.0 – https://github.com/esphome/esp-web-tools |

## Acknowledgements
The JK BMS Bluetooth protocol information published by the open-source community, for example
syssi/esphome-jk-bms and peff74/Arduino-jk-bms, was a useful reference. The data parsing of SmartBMS Touch
is an original ScanLabs implementation, derived from the ScanLabs ESP8266 Smart BMS Data Extractor.
