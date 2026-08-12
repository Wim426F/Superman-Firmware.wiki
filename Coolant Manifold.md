### Coolant Manifold

The reservoir has a capacitive coolant level sensor.
If the sensor detects the coolant reservoir is empty, the waterpumps will not run and the software will throw an alert.
Both coolant loops for the battery and powertrain have their own waterpump.
Depending on the octovalve position they can be separated or in series.


| Waterpump specifications |  |
|---|---|
| Type | Centrifugal |
| Motor | 3-phase BLDC |
| Maximum speed | 6000 rpm |
| Maximum flow rate | ~20 l/min |

![Supermanifold glycol side, as seen from the front](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/supermanifold-coolant.jpg)

### The octovalve

The octovalve is an 8-port rotary valve that has five positions.
Each of these positions connect different loops together.
This allows the system to transfer heat from any place you don't need it, to one where you do.
For each demand the controller selects the best source and sink and then moves the octovalve in the right position.
This is described in more detail in [[Control Algorithm]].

![All octovalve positions](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/octovalve-positions.svg)

⬅️ Back: [[Control Algorithm]] · Next: [[Refrigerant Manifold]]
