# How the Tesla Heat Pump Works

This page explains the physical system the Superman controller drives.
If a term is unfamiliar, check the [[Glossary]].

## The big idea: move heat, don't make it

A resistive heater turns 1 kW of electricity into 1 kW of heat. A **heat pump** uses a compressor and refrigerant to *move* heat from one place to another, delivering several kW of heat for each kW of electricity. The Tesla system takes this further: it can move waste heat from the motor, the battery, or the outside air and shuttle it wherever it's needed. That is what the controller manages.

![Basic overview](https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Schematics/basic-overview.svg)

## The three coolant loops

Coolant (water/glycol) carries heat *to and from* the major components. There are three loops:

- **Motor (powertrain) loop** - cools the motor and inverter; also a reliable *heat source* because the powertrain always produces some waste heat while driving.
- **Battery loop** - heats or cools the battery to keep it in its ideal temperature window.
- **Radiator loop** - exchanges heat with the outside air (ambient), acting as either a heat source or a heat sink.

## The three refrigerant loops

The refrigerant side has 5 heat exchangers. 
The 2 coolant heat exchangers are the bridge between the refrigerant and coolant system.

**Heating**
- Condensor cabin left
- Condensor cabin right
- Condensor coolant

**Cooling**
- Evaporator cabin
- Evaporator coolant


## The Supermanifold and Octovalve tie it all together

The **Supermanifold** integrates the valves, heat exchangers, and plumbing into one assembly. Its **Octovalve** is a multi-port rotary valve that re-routes coolant between the loops. This makes it possible that **heat can be moved between any loop**.


## System block diagram

---

➡️ Next: [[Control Algorithm]]
