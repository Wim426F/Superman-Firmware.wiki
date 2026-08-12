# Superman Controller Wiki

The **Superman controller** is a fully standalone controller that lets you reuse the Tesla heat pump system (the **Supermanifold**) in any EV conversion, classic car, kit car, or custom build. It gives you similar intelligent heating, cooling, and battery thermal management that a modern Tesla Model 3/Y has, without needing the rest of the Tesla car.

It plugs directly into the existing Supermanifold wiring harness and can be driven three ways:

- **Simple digital inputs** - for basic "heat the cabin / cool the cabin / preheat" control.
- **CAN bus** - for full control and diagnostics from a VCU or other device.
- **Web interface** - configure and monitor from a phone or laptop over WiFi (optional ESP32 module).

---

## Quick navigation

**Explanation**
- [[Home]]
- [[How the Tesla Heat Pump Works]]
- [[Control Algorithm]]
- [[Coolant Manifold]]
- [[Refrigerant Manifold]]

**Installation**
- [[Parts list]]
- [[Hardware Overview]]
- [[Connector and Pinout]]
- [[Installation - Mechanical and Plumbing]]
- [[Installation - Electrical and Wiring]]
- [[First Power-On]]

**Additional Information**
- [[Updating the Firmware]]
- [[Building from Source]]
- [[OTA Updates]]
- [[Web Interface and Configuration]]
- [[CAN-bus Reference]]
- [[Parameters Reference]]

**Support**
- [[Troubleshooting and FAQ]]
- [[Contributing]]

---

## What you get

<table border="0" cellpadding="0" cellspacing="0">
<tr>
<td valign="top" style="padding-right: 20px;">

| | |
|---|---|
| **Main MCU** | STM32F103 |
| **Power supply** | 12V DC (9-15V) |
| **Enclosure** | Aluminium (optional sealing for waterproofing) |
| **Connectivity** | ESP32 module (web interface + OTA updates) |
| **Control interfaces** | Digital inputs, CAN bus, web UI |
| **Source code & firmware** | https://github.com/Wim426F/Superman-Firmware |
| **Buy** | https://www.wimboone.com/shop/p/tesla-superman-heat-pump-controller |

</td>
<td valign="top">

<img src="https://raw.githubusercontent.com/Wim426F/Superman-Firmware/master/Hardware/Superman-controller.jpg" alt="Controller" width="280">

</td>
</tr>
</table>

---

*This wiki is a work in progress. If something is unclear or wrong, open an [issue](https://github.com/Wim426F/Superman-Firmware/issues).*
