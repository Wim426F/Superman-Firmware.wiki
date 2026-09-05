# Control Algorithm

The supermanifold runs on one core idea. For any demand, find the most efficient source and sink available, and route the heat between those.


## The core idea

Every heating or cooling job is a choice between several options. The controller scores each option by its ΔT and picks the best one.

### For heating demands (e.g. cabin or battery heating)

- **Objective:** select the most efficient heat source available.
- **Key metric:** `ΔT = target_temp − source_temp`
- **Selection:** choose the **hottest** available source — the one with the *smallest* ΔT. A hotter source means less work to reach the target, so less energy used.
- **Available sources:**
  - **Powertrain** — always available (the motor constantly generates waste heat).
  - **Battery** — available if it isn't too cold.
  - **Ambient** — always available.
  - **Recirculation** — always available; runs the compressor to make its own heat at **COP = 1** (last-resort source).

### For cooling demands (e.g. powertrain, battery, or cabin cooling)

- **Objective:** select the most efficient heat sink available.
- **Key metric:** `ΔT = target_temp − sink_temp`
- **Selection:** choose the coldest available sink — the one with the *largest* ΔT. A colder sink rejects heat more efficiently.
- **Available sinks:**
  - **Battery** — available if it isn't too hot.
  - **Ambient** — always available.

## Decision flow

```mermaid
flowchart TD
    A[Demand received] --> B{Heating or cooling?}

    B -->|Heating| C[List available heat SOURCES<br/>Powertrain, Battery, Ambient, Recirculation]
    C --> D["For each source:<br/>ΔT = target − source_temp"]
    D --> E[Pick smallest ΔT<br/>= hottest source]
    E --> F[Route heat from that source<br/>via manifold / octovalve]

    B -->|Cooling| G[List available heat SINKS<br/>Battery, Ambient]
    G --> H["For each sink:<br/>ΔT = target − sink_temp"]
    H --> I[Pick largest ΔT<br/>= coldest sink]
    I --> J[Reject heat to that sink<br/>via manifold / octovalve]

    F --> K[Drive compressor / fan / valves]
    J --> K
```


### Example: Heating the cabin

- **Sources:** Powertrain (30 °C), Battery (15 °C, if available), Ambient (5 °C).
- **Target:** Cabin at 20 °C.
- **ΔT:** Powertrain = 20 − 30 = **−10 °C**, Battery = 20 − 15 = 5 °C, Ambient = 20 − 5 = 15 °C.
- **Choice:** **Powertrain** — smallest ΔT (−10 °C), the hottest source. The motor is already hotter than the cabin target, so its heat is nearly free to use.

### Example: Cooling the powertrain

- **Sinks:** Battery (10 °C, if available), Ambient (25 °C).
- **Target:** Powertrain at 35 °C.
- **ΔT:** Battery = 35 − 10 = **25 °C**, Ambient = 35 − 25 = 10 °C.
- **Choice:** **Battery** — largest ΔT (25 °C), the coldest sink. Dumping heat into the cool battery mass rejects it more effectively than the warm outside air.

### Availability rules

A source or sink is only chosen if it's actually usable:

- The **battery** can be a source only if it isn't too cold, and a sink only if it isn't too hot. This makes sure the battery is never outside its working limits.
- **Powertrain**, **ambient**, and **recirculation** are treated as always available.

If there are multiple requirements at the same time, the software will order them based on priority.
These are in the following order: Cabin->Battery->Powertrain.
For example when the cabin demands 5kW cooling and battery needs 10kW cooling, but the system only has 8kW capacity.
The cabin will get 5kW and the battery the remaining 3kW.

> **Disclaimer:** 
> Overheating of the system can still happen, even with the system working at full capacity. It is up to the user to derate power draw accordingly.


Once the algorithm has picked a source and a sink, the manifold has to actually route the heat. That happens in two coordinated layers:

- [[Coolant Manifold]]
- [[Refrigerant Manifold]]

## Refrigerant control

Two control loops act on the refrigerant cycle. One moves a valve, the other drives the compressor. The loops run together. The valve fixes the temperature for the current flow. The compressor changes the flow when the valve alone is not enough.

- **Inner loop, the expansion valve (EXV).** The EXV is the restriction. A narrower opening lowers the pressure on the cold side, which lowers the temperature there. The loop drives that temperature to the setpoint. In cooling it watches the compressor inlet. In heating it watches the compressor outlet.
- **Outer loop, the compressor.** Compressor duty sets how much refrigerant flows, and so sets the total heating or cooling capacity. The outer loop reads the valve position. If the valve is nearly closed and the temperature is still above the setpoint, it raises duty. If the valve is nearly open and the temperature is still below, it lowers duty.

The controller starts at a high compressor duty, then lowers the duty step by step to the minimum that holds the setpoint. That minimum is the most efficient point: the least compressor work that keeps the temperature on target.

See [refrigerant control](https://github.com/Wim426F/Superman-Firmware/blob/master/Refrigerant_control.md) for the full loop logic, all the constants, and the start-up and idle behavior.

---

⬅️ Back: [[How the Tesla Heat Pump Works]] · Next: [[Coolant Manifold]]