# SmartBMS Touch – ScanLabs Smart BMS Data Extractor for ESP32 (SSBdE32-CYD)

<!-- release:start -->
**Latest release: 3.1.0** (31 December 2026) - [release notes](CHANGELOG.md)

**[Install the firmware from your browser on www.ScanLabs.it](https://www.scanlabs.it/install/cyd/)**<br>
Connect the board with a USB data cable, choose its type and press **Install**: no flashing tool needed. Use Chrome or Edge on a computer.
It is a complete installation and erases the settings.

**All ScanLabs firmware and web installers:** [www.scanlabs.it/downloads](https://www.scanlabs.it/downloads/)<br>
**Web site:** [www.ScanLabs.it](https://www.scanlabs.it)
<!-- release:end -->

Bluetooth (BLE) BMS monitor for **JK**, **DALY** and **JBD** smart BMS, built on low-cost ESP32 boards:
the "Cheap Yellow Display" (CYD) touch screens and a plain ESP32 module without display (**Node**).

**BUILD YOURSELF** – guide and support on https://www.scanlabs.it<br>
**FORUM** – https://dalybmswifi.com/forum

> This repository contains only the public material: ready-to-flash firmware, release notes and
> documentation. The source code is not published. See [LICENSE.md](LICENSE.md) before use.

## Supported BMS

- **JK BMS** with Bluetooth (JK02 protocol, e.g. JK-B2A20S20P , JK-PB2x )
- **DALY** smart BMS with Bluetooth ( Tested on former and New models)
- **JBD** (Xiaoxiang) smart BMS with Bluetooth (new in 3.0.0)

## Supported hardware

| Firmware     | Board                                            | Notes                                            |
| ------------ | ------------------------------------------------ | ------------------------------------------------ |
| `28`         | CYD 2.8″ 320×240 (ESP32-2432S028)                | touch display                                    |
| `35-ST7796`  | ESP32 3.5″ 480×320, ST7796 controller            | touch display                                    |
| `35-ILI9488` | ESP32 3.5″ 480×320, ILI9488 controller           | **experimental**, not yet tested on a real board |
| `node`       | ESP32-WROOM NodeMCU DevKit, no display, no PSRAM | used only from its web pages                     |

All boards are classic ESP32 with 4 MB flash. **PSRAM is detected at boot**: the same firmware runs on boards with and without PSRAM, but some features need it (table below). Most 2.8″ ESP32-2432S028 boards have no PSRAM: check your board.

## Two roles

- **Server** – connects to up to 8 BMS over Bluetooth LE (more than one needs PSRAM and Supporter status) and publishes the data (web pages, MQTT, Modbus TCP, Home Assistant, remote displays).
- **Display** – shows the data of one or more Servers, received over MQTT or Modbus TCP. No Bluetooth LE.

## Features by hardware

| Feature                                                         | Node<br>(no display, no PSRAM) | Display board<br>**without** PSRAM                  | Display board<br>**with** PSRAM |
| --------------------------------------------------------------- |:------------------------------:|:---------------------------------------------------:|:-------------------------------:|
| **Server role** (BMS over Bluetooth)                            | ✅                              | ⚠️ possible, not recommended                         | ✅                               |
| **Display role** (data from a Server)                           | –                              | ✅ recommended                                       | ✅                               |
| *As Server*                                                     |                                |                                                     |                                 |
| BMS connected at the same time                                  | 1                              | 1                                                   | up to 8 ¹                       |
| Local touch screen                                              | –                              | ✅                                                   | ✅                               |
| Web pages, charts, power and SOC history                        | ✅                              | ✅                                                   | ✅                               |
| MQTT publish (JSON / flat), Last Will                           | ✅                              | ✅                                                   | ✅                               |
| MQTT over **TLS**                                               | ✅                              | ❌ not enough RAM: use plain MQTT                    | ✅                               |
| Home Assistant MQTT discovery                                   | ✅                              | ✅ (plain MQTT)                                      | ✅                               |
| Modbus TCP server and client                                    | ✅                              | ✅                                                   | ✅                               |
| Packets for remote Tasmota / SmartBMS Touch displays            | ✅                              | ✅                                                   | ✅                               |
| BLE repeater (the original BMS app connects through the device) | –                              | ✅                                                   | ✅                               |
| Display mirror in the browser                                   | –                              | –                                                   | ✅                               |
| Over-the-air self update                                        | ✅                              | ⚠️ not enough RAM: update with the browser installer | ✅                               |
| *As Display*                                                    |                                |                                                     |                                 |
| Data from a Server over MQTT                                    | –                              | ✅                                                   | ✅                               |
| Data from a Server over MQTT with TLS                           | –                              | ⚠️ possible, little RAM left                         | ✅                               |
| Data from a Server over Modbus TCP                              | –                              | ✅                                                   | ✅                               |
| Dashboards (BMS shown)                                          | –                              | 1 over MQTT, 2 over Modbus TCP                      | up to 8                         |
| Automatic setup from `config.txt` ²                             | –                              | ✅                                                   | ✅                               |
| Over-the-air self update                                        | –                              | ✅                                                   | ✅                               |
| *Common*                                                        |                                |                                                     |                                 |
| WiFi setup from the browser installer (Improv)                  | ✅                              | ✅                                                   | ✅                               |
| Fallback access point `SmartBMS-Touch-XXXXXX` (QR on the screen) | ✅ (no QR)                      | ✅                                                   | ✅                               |

¹ Every BMS after the first needs both PSRAM and Supporter status; the number is set with "BMS managed" in the BLE page (default 2).<br>
² Put the `config.txt` exported by a Server ("GENERATE TASMOTA CONFIG") or by the ESP8266 SmartBMS Bridge (aka SSBdE ) in the root of the file system (web page File manager) and restart: the board becomes a Display over MQTT with the WiFi and broker of the Server , deletes the file and restarts. No effect on the Node.

## Supporter: features and limits

A **Supporter** is anyone who supports the project in some way, donations included. Supporter status is tied to the chip and checked online at boot; any other board is **Not a Supporter**. **The Display role has no limits.**
Running as **Not a Supporter**: the Server remains operational with the limits listed below.

| Function                                              | Supporter                       | Not a Supporter                                |
| ----------------------------------------------------- | ------------------------------- | ---------------------------------------------- |
| BMS connected                                         | up to 8 (from the second, PSRAM needed) | **1**                                  |
| MQTT publish interval                                 | from 1 s                        | **minimum 60 s**                               |
| Modbus TCP server registers update                    | at every BMS reading (1 s)      | **every 60 s**                                 |
| Local screen refresh                                  | normal                          | **at most every 10 s**                         |
| DashBoard ID and name for remote displays             | 1–99, configurable              | **fixed to 1**                                 |
| Remote display options                                | all                             | some options disabled                          |
| Remote display packets of BMS 2–8                     | sent                            | not sent                                       |
| MQTT commands (charge / discharge / balance switches) | ✅                               | **not executed**                               |
| Modbus TCP commands (command registers)               | ✅                               | **not executed**                               |
| Boot                                                  | normal                          | "not verified" screen for 10 s (can be closed) |

Always available without limits: BMS reading, web pages, charts and history, display
mirror, BLE repeater, screen settings and touch calibration, self update.

How to become a Supporter: see the Supporter section on https://www.scanlabs.it/projects/cyd/ – help: https://dalybmswifi.com/forum

## Install

- **Browser (recommended):** https://www.scanlabs.it/install/cyd/ – choose the board, press Install,
  then **Connect to Wi-Fi**. Details in [docs/INSTALL.md](docs/INSTALL.md).
- **esptool / other flashers:** files in [firmware/](firmware/) – see [firmware/README.md](firmware/README.md).

A complete installation erases settings and history; Supporter status stays valid (it belongs to the chip).
Installed boards update themselves over the air.

## Release notes

See [CHANGELOG.md](CHANGELOG.md).

## Disclaimer

SmartBMS Touch (Smart BMS Data Extractor for ESP32) is a ScanLabs **DIY (Do It Yourself)** project,
provided free of charge and **without any warranty**. The creators and maintainers are not responsible
for any issue, damage or consequence arising from building or using it: **use it entirely at your own
risk**. Working on batteries and BMS can be dangerous. Partial or full sharing of this material is
allowed only if ScanLabs is explicitly acknowledged and referenced as the original owner. Unless
explicitly agreed, modifying the web page layout is not permitted. Full terms in [LICENSE.md](LICENSE.md).

JK / Jikong, DALY, Tasmota and Home Assistant are trademarks of their respective owners. This project
is not affiliated with or endorsed by them.

© 2026 ScanLabs Eng. – www.ScanLabs.it
