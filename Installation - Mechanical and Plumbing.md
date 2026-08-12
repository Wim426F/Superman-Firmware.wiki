# Installation, mechanical and plumbing

> [!WARNING]
> **Refrigerant pressure**
> The refrigerant side is a pressurised system. A certified technician with
> recovery equipment must open or charge it. EU F-gas and US EPA 609 rules
> apply. Do not vent refrigerant to atmosphere.

> [!WARNING]
> **High voltage**
> The compressor operates at high voltage. Isolate the the high voltage side before you work on the system.

## 1. Mount the Supermanifold and the compressor

> [!CAUTION]
> **Vibration**
> Use anti-vibration mounts for the compressor.

> [!CAUTION]
> **Grounding**
> Make sure to connect a ground wire from compressor to chassis.

Mount the assembly as shown in the picture below. Do not install in any other position.

![Supermanifold front](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Hardware/Heatpump-assembly.jpg)


## 2. Connect the coolant hoses

Use the connectors from the installation kit.
1. Connect the battery loop.
2. Connect the powertrain loop.
3. Connect the radiator loop.
4. Connect the temperature sensors inline with the hoses. Pay attention that the sensors are placed on the return lines to the manifold.
5. Connect the ambient temperature sensor in front of the radiator in the airflow.

![Supermanifold front](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/supermanifold-front.jpg)

![Supermanifold rear](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/supermanifold-rear.jpg)

![Supermanifold front](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/sensors.jpg)


## 3. Cabin heating

There are two methods to heat the cabin.

| Method | Description |
|---|---|
| Tesla HVAC housing | Reuses the entire Tesla HVAC housing with its condensors and evaporator |
| Cabin coolant condenser | Heats the cabin through coolant. This makes it possible to leave your existing HVAC housing intact. |

![Cabin heating modification, plate condenser and heater core](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/cabin-heating-modification.png)

## 4. Fill and bleed the coolant

1. Fill the coolant system. Use G-48 coolant only.
2. Bleed the coolant system by pulling a vacuum on the fill cap.
3. Run the waterpumps to purge remaining air. See [[First Power On]] how to run the waterpumps.
3. Check the coolant level.

## 5. Charge the refrigerant

> [!WARNING]
> **Certified technician**
> A certified technician must do this step. EU F-gas and US EPA 609 rules apply.

> [!CAUTION]
> **Oil type**
> Select the refrigerant oil for the compressor type. Never mix different types of air conditioning system oil.
> Do not use standard PAG oil. This will cause a short-circuit of the compressor motor.

| Compressor | Oil |
|---|---|
| Sanden 45CC: 1582668-xx-x | POE RB100EV |
| Denso 41CC: 1501256-xx-x | POE ND-11 |

The refrigerant type depends on the sales region of the donor vehicle.
Most vehicles are R1234yf, some countries use R134.

Charge quantities:

| Item | Nominal | Minimum | Maximum |
|---|---|---|---|
| Refrigerant | 1020 g | 1000 g | 1040 g |
| Oil | 256 g | 250 g | 262 g |

1. Evacuate the refrigerant system.
2. Charge the oil to 256 g.
3. Charge the refrigerant to 1020 g.

➡️ Next: [[Installation - Electrical and Wiring]]