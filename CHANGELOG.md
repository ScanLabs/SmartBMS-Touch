# Release notes – SmartBMS Touch (SSBdE32-CYD)

## 2.0.1 – December 2026

Maintenance release for Servers with two BMS.

- **Fix – second BMS:** in rare cases the second BMS could stay shown as "connected" with no data
  ("offline" in All BMS) until the device was restarted. The device now detects a lost link by itself and
  reconnects.
- **Fix – BMS that connects but sends no data:** if no valid data arrives after the connection, the data
  request is sent again; after 2 minutes without valid data the BMS is disconnected and connected again.

Update: installed boards update themselves over the air; otherwise use the browser installer or the files
in [firmware/2.0.1](firmware/2.0.1/).

## 2.0.0 – December 2026

First public release of the ESP32 version.

- **Boards:** 
  - ESP32 CYD 2.8″ (ESP32-2432S028)
  - ESP32 CYD 3.5″ ST7796, ESP32 3.5″ ILI9488 (ESP32-4832S058)
  - Node (ESP32-WROOM-32 without display).
- **BMS over Bluetooth:** JK and DALY; up to 2 BMS at the same time on boards with PSRAM (Supporter).
- **Roles:** Server (reads the BMS) and Display (shows one or more Servers over MQTT or Modbus TCP).
- **Touch screen:** state with SOC gauge and daily min/max, cells, 1–24 h charts, settings, touch
  calibration, rotation of pages.
- **Web pages:** overview of all BMS, charts, MQTT, Modbus, Home Assistant, WiFi, file manager,
  display mirror (PSRAM), login.
- **MQTT:** JSON and flat formats, TLS, Last Will, Home Assistant discovery, IoT MQTT Panel export,
  packets for remote Tasmota displays.
- **Modbus TCP:** server (register map v2) and client.
- **BLE repeater:** the original JK / DALY app connects to the BMS through the device.
- **Over-the-air self update** of firmware and web pages.
- **Browser installer** with WiFi setup over USB (Improv) for all boards.
- **Automatic Display setup** from a `config.txt` exported by a Server or by the ESP8266 dongle.
- Memory optimisations for boards without PSRAM.
