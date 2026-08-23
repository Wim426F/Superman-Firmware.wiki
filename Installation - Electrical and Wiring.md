# Installation, electrical and wiring

> [!WARNING]
> **High voltage**
> The compressor runs on the vehicle high voltage system. 
> Isolate the high voltage system before you work on it.

> [!CAUTION]
> **Controller shutdown**
> Never disconnect the Supermanifold harness from the Superman controller while it is running,
> As this may result in permanent damage to the controller.

## 1. Connect the Supermanifold harness

1. Connect the 64 pin header from the supermanifold to the Superman controller.

## 2. Connect the Superman controller

The 48-pin CMC connector carries the supply and the interface signals to the controller.

![Pinout diagram](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/cmc_48pin_connector_pinout.svg)


| Signal | Notes | Wire gauge
|---|---|---|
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
| +12V POWER | constant 12V supply | 2.5 mm² |
| GND | power ground | 2.5 mm² |

1. Connect the +12V POWER terminal through a 30 A fuse.
2. Connect the +12V KEY terminal to the vehicle key-on switch.
3. Connect the GND terminal to the chassis.

## 3. Connect the digital inputs

The digital inputs command cabin heating left, cabin heating right, cabin cooling and preheat.

1. Connect a switch to each digital input you use. The switch must be wired 12V on enable.

## 4. Connect the temperature sensors

| Sensor | Position |
|---|---|
| Ambient air | Outside air, in front of the radiator in open airflow |
| Battery | Battery coolant loop outlet |
| Powertrain | Powertrain coolant loop outlet |

1. Connect each sensor to its input.
2. Connect the sensor GND to the corresponding pin on the 48 pin connector.


## 5. Connect the PWM outputs

| Output | Signal |
|---|---|
| Radiator fan | 12 V PWM |
| External waterpump | 12 V PWM |

1. Connect the radiator fan.
2. Connect external waterpump only if you are installing the option "Cabin coolant condensor".

## 6. Connect the CAN bus

1. Connect CAN-H to pin AK2
2. Connect CAN-L to pin AK1
3. Install a 120 Ω resistor at each physical end of the wiring.
4. Measure the resistance between CAN-H and CAN-L. The value must be 60 Ω.

## 7. Connect HV to the compressor

> [!WARNING]
> **High voltage**
> Isolate the high voltage system before you connect the compressor.

- Route the sensor wiring away from the high voltage cables.
- See pictures below for polarity of the connectors.

![High voltage connector pinout](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/HV_connector_pinout.png)

![Compressor high voltage pinout](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/HV_compressor_pinout.png)



➡️ Next: [[First Power-On]]