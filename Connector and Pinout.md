# Connector and Pinout

48-pin CMC connector

![Pinout diagram](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/cmc_48pin_connector_pinout.svg)


| Signal | Notes |
|---|---|
| PWM FAN | 12V PWM, radiator fan |
| PWM PUMP | 12V PWM, for optional external waterpump|
| TEMP AMB | ambient air temperature sensor |
| SENS GND | temperature sensor ground |
| COOL CABIN | digital input to cool cabin (both sides) |
| HEAT CAB L | digital input to enable heating on right side of cabin |
| HEAT CAB R | digital input to enable heating on left side of cabin |
| PRE HEAT | digital input to enable pre-heating of cabin or battery|
| CAN LOW | CAN-bus low |
| CAN HIGH | CAN-bus high |
| +12V KEY | key-on / wakeup |
| +12V POWER | constant 12V supply |
| GND | power ground |

## High voltage connectors

> [!WARNING]
> **High voltage**
> Isolate the high voltage system before you work on these connectors.

![High voltage connector pinout](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/HV_connector_pinout.png)

![Compressor high voltage pinout](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/HV_compressor_pinout.png)


⬅️ Back: [[Hardware Overview]]
