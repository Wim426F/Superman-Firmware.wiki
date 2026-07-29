# CAN-bus Reference

- Bus speed: 500 kbit/s
- ID format: standard, 11-bit
- Topology: single bus shared by controller, compressor and external equipment

## Overview of IDs

| ID | Source | Target | Rate | Purpose |
|------|--------|--------|------|---------|
| `0x221` | Superman | Compressor | 50 ms | VCFRONT emulation (arbitrated) |
| `0x227` | Compressor | Superman | 100 ms | Compressor feedback |
| `0x281` | Superman | Compressor | 100 ms | Compressor command |
| `0x2D1` | Superman | Compressor | 100 ms | VCFRONT emulation (arbitrated) |
| `0x321` | Superman | Compressor | 1 s | VCFRONT emulation (arbitrated) |
| `0x3A1` | Superman | Compressor | 100 ms | VCFRONT emulation (arbitrated) |
| `0x545` | Superman | Compressor | 50 ms | VCFRONT emulation (arbitrated) |
| `0x6E0` | Your ECU | Superman | 100 ms | Requests + system temperatures |
| `0x6E1` | Superman | Any listener | 100 ms | Superman status |
| `0x6E2-0x6E7` | reserved | reserved | reserved | This range is reserved by superman for future use |

---

## Reserved IDs (compressor traffic)

`0x227` and `0x281` carry compressor feedback and commands. `0x221`, `0x2D1`, `0x321`, `0x3A1` and `0x545` are Tesla vehicle messages required by the compressor; it will not run without them.

Other controllers, such as the Tesla PCS charger controller, emulate the same vehicle messages. Two nodes sending one ID causes bus errors, so the five emulated IDs are arbitrated: the controller listens for 1.5 s after boot, then transmits an ID only if it has been silent for more than 500 ms. Transmission stops while another node owns an ID and resumes 500 ms after that node goes silent.

| Parameter | Meaning |
|-----------|---------|
| `canemu` | `0` = auto arbitration (default), `1` = always transmit, `2` = never transmit |
| `emu_active` | Bitmask of IDs currently transmitted: bit0 `0x221`, bit1 `0x2D1`, bit2 `0x321`, bit3 `0x3A1`, bit4 `0x545` |

Set `canemu = 2` if a real VCFRONT or another emulator permanently owns these messages. 
This may cause the compressor to not work, in this case it is recommended to split the CAN bus into two.

---

## `0x6E0`: Requests and temperatures (RX, 6 bytes)

Processed only when parameter `canio` is set to `CAN_IO`.

| Byte | Signal | Unit | Encoding |
|------|--------------------------|------|----------------------|
| 0 | Cabin cooling request | | `1 = true, 0=false` |
| 1 | Cabin heating request, left | | `1 = true, 0=false` |
| 2 | Cabin heating request, right | | `1 = true, 0=false` |
| 3 | Preheat request | | `1 = true, 0=false` |
| 4 | Battery temperature | °C | `raw = value + 40` |
| 5 | Powertrain temperature | °C | `raw = value + 40` |

Bytes 4 and 5 are optional. The controller derives battery and powertrain temperature from the return coolant sensors by default. Send these bytes to control against the pack or motor temperature directly. `0x00` and `0xFF` are treated as not sent; senders may use DLC 4 or pad with `0xFF`. 

Recommended cycle time: 100-500ms.
If this message stops arriving for 2000ms, the controller reverts to physical inputs.

---

## `0x6E1`: Superman status (TX, 8 bytes, 100 ms)

| Byte | Signal | Encoding |
|------|--------|----------|
| 0 | Opmode (bits 0-1), CompressorState (bits 2-5), HeatTransferMode (bits 6-7) | Opmode: `0=Off,1=Run,2=Preheat`. CompressorState: `0=None,1=Normal,2=Wait,3=Fault,4=SoftStart,5=SoftShutdown,15=SNA`. HeatTransferMode: `0=Passive,1=DominantHeating,2=DominantCooling` |
| 1-2 | Fault bitmask (16-bit, little endian) | bit0=CompressorTimeout, bit1=CompressorFault, bit2=RefrigerantHighP, bit3=RefrigerantLowP, bit4=PressureSensorFault, bit5=TempSensorFault, bit6=CoolantLow, bit7=PumpBatteryFault, bit8=PumpPowertrainFault, bit9=OctovalveFault, bits 10-15 reserved |
| 3 | Thermal demand flags | Bitmask: `1=CoolCabin, 2=CoolBattery, 4=CoolPowertrain, 8=HeatCabinL, 16=HeatCabinR, 32=HeatBattery, 64=RadiatorDefrost` |
| 4 | HV power draw | `value = raw * 0.1 kW`, 0-25.5kW range |
| 5 | Alive counter | Increments every transmit |
| 6-7 | Reserved | |
