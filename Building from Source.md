# Building from Source

You only need this if you want to modify the firmware or build the latest yourself. If you just want to run the controller, grab the prebuilt `stm32_superman.bin` / `.hex` from the repo and see [[Updating the Firmware]].

## Prerequisites

You need the **arm-none-eabi** toolchain.

On Ubuntu/Debian:

```bash
sudo apt-get install git gcc-arm-none-eabi
```

Toolchain downloads for other platforms: https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads

## Get the dependencies

The only external dependencies are **libopencm3** and **libopeninv** (both from the openinverter project). Fetch and build them with:

```bash
make get-deps
```

## Build

```bash
make
```

This produces `stm32_superman.bin` and `stm32_superman.hex`.

## Upload

Upload the result to the board using any of:
- an ST-link adapter,
- Openinverter CAN tool to upload over CAN-bus using a USB adapter.
- the ESP8266/ESP32 web interface.

Details on each method: [[Updating the Firmware]].

## Related pages
- [[Updating the Firmware]]
- [[OTA Updates]]

⬅️ Back: [[Updating the Firmware]]
