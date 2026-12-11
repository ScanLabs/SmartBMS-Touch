# Firmware files – SmartBMS Touch (SSBdE32-CYD)

One folder per version. For each board type (`28`, `35-ST7796`, `35-ILI9488`, `node`):

| File | Use | Address |
|---|---|---|
| `SSBdE32-CYD-<type>-<version>-factory.bin` | complete installation: bootloader, partitions, firmware, updater, web pages. **Erases settings and history** | `0x0` |
| `SSBdE32-CYD-<type>-<version>-ota.bin` | main firmware only, keeps settings and web pages (same partition layout required) | `0x10000` |

`SHA256SUMS.txt` lists the checksum of every file.

The easiest way is the browser installer: https://www.dalybmswifi.com/install/

## esptool (advanced)
Classic ESP32, 4 MB flash. Example on COM5:

```
# complete installation (erases everything)
esptool --chip esp32 --port COM5 --baud 921600 write_flash 0x0 SSBdE32-CYD-28-2.0.0-factory.bin

# firmware only, settings kept
esptool --chip esp32 --port COM5 --baud 921600 write_flash 0x10000 SSBdE32-CYD-28-2.0.0-ota.bin
```

Use `--baud 460800` if writing fails. A wrong board type does not damage the board: install the right one.

Use of these files is subject to [LICENSE.md](../LICENSE.md).
