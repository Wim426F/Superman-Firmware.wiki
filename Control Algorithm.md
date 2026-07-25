# Control Algorithm

This page explains how the controller decides what to do.
The whole system runs on one core idea: for any demand, pick the most efficient source or sink available, measured by temperature difference (ΔT).

## The core principle

Every heating or cooling job is a choice between several options. The controller scores each option by its ΔT and picks the best one.

### For heating demands (e.g. cabin or battery heating)

- **Objective:** select the most efficient **heat source** available.
- **Key metric:** `ΔT = target_temp − source_temp`
- **Selection:** choose the **hottest** available source — the one with the *smallest* ΔT. A hotter source means less work to reach the target, so less energy used.
- **Available sources:**
  - **Powertrain** — always available (the motor constantly generates waste heat).
  - **Battery** — available if it isn't too cold.
  - **Ambient** — always available.
  - **Recirculation** — always available; runs the compressor to make its own heat at **COP = 1** (last-resort source).

### For cooling demands (e.g. powertrain, battery, or cabin cooling)

- **Objective:** select the most efficient **heat sink** available.
- **Key metric:** `ΔT = target_temp − sink_temp`
- **Selection:** choose the **coldest** available sink — the one with the *largest* ΔT. A colder sink rejects heat more efficiently.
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

## Worked examples

### Heating the cabin

- **Sources:** Powertrain (30 °C), Battery (15 °C, if available), Ambient (5 °C).
- **Target:** Cabin at 20 °C.
- **ΔT:** Powertrain = 20 − 30 = **−10 °C**, Battery = 20 − 15 = 5 °C, Ambient = 20 − 5 = 15 °C.
- **Choice:** **Powertrain** — smallest ΔT (−10 °C), the hottest source. The motor is already hotter than the cabin target, so its heat is nearly free to use.

### Cooling the powertrain

- **Sinks:** Battery (10 °C, if available), Ambient (25 °C).
- **Target:** Powertrain at 35 °C.
- **ΔT:** Battery = 35 − 10 = **25 °C**, Ambient = 35 − 25 = 10 °C.
- **Choice:** **Battery** — largest ΔT (25 °C), the coldest sink. Dumping heat into the cool battery mass rejects it more effectively than the warm outside air.

## Availability rules

A source or sink is only chosen if it's actually usable:

- The **battery** can be a source only if it isn't too cold, and a sink only if it isn't too hot. This makes sure the battery is never outside its working limits.
- **Powertrain**, **ambient**, and **recirculation** are treated as always available.

Conflicting requirements are resolved by choosing the highest priority one.
These are in the following order: Cabin->Battery->Powertrain.
E.g. when cabin demands 5kW cooling and battery needs 10kW cooling, but system has 8kW capacity, cabin will get 5kW and battery 3kW.

**Disclaimer:** Overheating of the system can still happen, even with the system working at full capacity. It is up to the user to derate power accordingly.

## Why efficiency-first matters

By always reaching for the hottest source or coldest sink, the controller minimises compressor work. This is what gives the Tesla system its efficiency edge over a simple resistive heater or a fixed A/C setup. When even the hottest source drops below working temperature of the heatpump (e.g. -30 °C), it falls back to **recirculation** at COP = 1 so you still get heat, just less efficiently.

## How the choice is physically delivered

Once the algorithm has picked a source and a sink, the manifold has to actually route the heat. That happens in two coordinated layers:

- [[Octovalve Position Mapping]] — the **coolant side**: which loops are connected, and how.
- [[Refrigerant Valve Settings]] — the **refrigerant side**: how the expansion valves and solenoid are set.

---

⬅️ Back: [[How the Tesla Heat Pump Works]] · Next: [[Octovalve Position Mapping]], then [[Hardware Overview]]
