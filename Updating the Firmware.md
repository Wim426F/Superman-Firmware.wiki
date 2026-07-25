# Updating the Firmware

There are two things that live in flash: the **bootloader** and the **application firmware**.

> ⚠️ **Connection** 
Make sure you have a stable wireless or wired connection over CAN-bus. If the update process halts during uploading, the firmware may get bricked.
This requires reflashing over SWD using a ST-Link.

## Flash the application firmware

You have three options:

1. **JTAG/SWD adapter** - flash the built `stm32_superman.bin.hex` directly. Prebuilt binaries are in the repo root.
2. **Openinverter CAN tool** - upload over CAN-bus using a USB adapter.
3. **ESP web interface** - upload over WiFi from the browser (needs the WiFi module and the bootloader in place). Web interface project: https://github.com/jsphuebner/esp8266-web-interface


## The firmware
- `stm32_superman.bin` and `stm32_superman.hex` in the [repo root](https://github.com/Wim426F/Superman-Firmware).

## Related pages
- [[Building from Source]] - compile the firmware yourself.
- [[OTA Updates]] - update over WiFi.
- [[Web Interface and Configuration]] - the ESP32 web UI.
- [[Troubleshooting and FAQ]] - If you encounter any problems.

⬅️ Back: [[Hardware Overview]]
