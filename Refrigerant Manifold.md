# Refrigerant Manifold

Refrigerant side valve positions per operating mode. Coolant side routing: [[Octovalve Position Mapping]].

### Components

| ID | Description | 
|---|---|
| EXV1 | Expansion valve: evaporator coolant  (chiller) |
| EXV2 | Expansion valve: evaporator cabin  |
| EXV3 | Expansion valve: evaporator recirculation |
| EXV4 | Expansion valve: condenser coolant (LCC) |
| EXV5 | Expansion valve: condenser cabin left |
| EXV6 | Expansion valve: condenser cabin right |
| SOLENOID | Evaporator solenoid NC: condensor coolant (LCC)|
| Sensor | Refrigerant pressure & temperature sensors |
| LCC | Coolant Condensor |
| Chiller | Coolant evaporator

### Valve roles

The expansion valves in front of the condensors are for flow dividing.
This makes it possible to split cooling or heating between powertrain and cabin.
For example powertrain can be set 30% and cabin 70% of the flow to prioritize the cabin.
These are thus not used like expansion valves but more like proportional valves. Tesla kept these the same parts as the actual expansion valves.

The solenoid enables a low resistance path to the LCC. This allows more throughput than the "proportional valve" to the LCC.
This option is automatically selected if flow dividing isn't needed.

Expansion valve 3 enables recirculation.
This mode is selected when the environment temperature is too low to extract meaningful heat through any evaporator.
It works by evaporating into the inlet of the compressor.
The COP in this mode is exactly 1, as it turns all the electrical energy of the compressor into heat.


![Supermanifold](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/supermanifold-refrigerant.jpg)

![Refrigerant circuit schematic](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/schematic-refrigerant.svg)


⬅️ Back: [[Octovalve Position Mapping]]