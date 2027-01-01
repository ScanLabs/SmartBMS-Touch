# Release notes – SmartBMS Touch (SSBdE32-CYD)

## 3.1.0 – December 2026

- **New – display, Dashboard:** a new Status page, as an alternative to the Classic one (boards with
  PSRAM): SOC widget, cell list with bars that scrolls by itself or with the stylus, CHG / DSG / BAL
  switches, total voltage and power, live current graph and alarm box. Tap the cells for the Cells page,
  the switches for the Controls page, the alarm box for the list of alarms.
- **New – display, Controls page:** large Charge / Discharge / Balance switches with confirmation
  (boards with PSRAM). Open it from the Dashboard, or with a long press on the switches of the Classic
  page. The Balance switch is available on JK only.
- **New – display, Cells page styles:** "Columns" (cell voltages as columns, resistances as resistors)
  and "Batteries" (cells as coloured batteries, resistances as resistors in a grid), besides the
  numbers (boards with PSRAM).
- **New – Local Display web page:** a single "Display layout" panel with pictures to choose the Status
  page, the SOC widget (gauge, ring or speedometer, now also on the Dashboard) and the Cells page style.
- **Change – Display web page:** the Tasmota display configuration is shown only in the Server role;
  the manual download button has been removed.
- **Change – Modbus web page:** the client JSON table now explains every value (register, unit, sign),
  with an example.
- **Change:** manuals and the IoT MQTT Panel Builder now come from www.scanlabs.it.
- **Change:** info buttons in System Config explain the limits of boards without PSRAM.
- **Fix:** the Cells page is drawn at once when it opens (no more delay the first time).
- **Fix:** minor bug fixes.

## 3.0.1 – December 2026

- Minor bug fix

## 3.0.0 – December 2026

- **New – BMS:** JBD (Xiaoxiang) support; up to 8 BMS at the same time on boards with PSRAM.
- **New – BLE page:** add a BMS by its address; per-BMS signal indicator, packets and bit/s;
  repeater shown on its BMS.
- **New – display:** brightness slider with AUTO mode (light sensor), also from the web page;
  ring-style and speedometer-style SOC widgets, selectable in Local Display.
- **New – display mirror:** Copy / Save PNG of the screen, selectable frame rate.
- **New:** diagnostics log in System Config, for troubleshooting.
- **New:** ScanLabs Engineering splash screen at power-on (about 5 s, tap the screen to skip).
- **Change:** cleaner serial console (only the boot summary and the IP address) and lighter web pages.
- **Fix – Bluetooth:** more stable connections with many BMS; stuck connections recover by themselves;
  a BMS with a weak signal is retried less often so it does not disturb the others.
- **Fix:** a BMS saved with the wrong type is corrected at the next connection.
- **Fix – BMS search:** faster with many Bluetooth devices around: devices that do not accept connections
  are no longer tested, and SEARCH ADD skips the devices already found not to be a BMS (SEARCH NEW tests
  everything again).
- **Fix:** repeater icon cut off in the All BMS page.
- **Fix – BLE repeater:** reliable start. The BMS is learned from the board's own connection to it, so it no
  longer has to be free and visible at boot; the repeater stays silent until the BMS is connected. The first
  time for a BMS the board restarts once by itself. The display and the BLE page show the state and the reason
  of any problem.
- **New – BLE repeater:** option "Name with Rep-" (display and BLE page, off by default): the repeater
  advertises as `Rep-<BMS name>`, so phone apps (Android) show it apart from the real BMS. Applied at once,
  without a restart.
- **New – setup:** the fallback access point is now named `SmartBMS-Touch-XXXXXX` (last 6 digits of the
  board's MAC address), so new boards can be told apart; the QR code on the screen follows the name.
- **New – Display role:** the brightness follows the Display page of the Server (levels Max / Med / Low
  with their times, AutoBrightness), like the Tasmota displays.
- **Change – 3.5" boards:** new boards, or after a factory reset, start rotated by 180° with the touch
  X axis inverted (can be changed in the LCD settings).
- **Change:** the web pages are titled "SmartBMS Touch (SSBdE32-CYD)".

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
