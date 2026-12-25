# Cooker Card

Animated Home Assistant Lovelace card for kitchen appliances driven by an enum status
sensor (air fryers, rice cookers, and similar MIoT-style devices). Reusable across
multiple appliances the same way `proxmox-card` is reused across multiple nodes —
one component, configured per device.

![Cooker card showing an air fryer at 180 °C, with demo data](screenshot.png)

## Installation

Add this repository to HACS as a custom **Dashboard** repository and install it.

```yaml
type: custom:cooker-card
entity: sensor.air_fryer_status
name: Air Fryer 6.5L
icon: mdi:toaster-oven
accent: "#ff8a00"
shape: air-fryer
primary:
  entity: number.air_fryer_target_temperature
  label: temperatură țintă
left_time: sensor.air_fryer_left_time
fault: sensor.air_fryer_fault
selects:
  - entity: select.air_fryer_mode
    name: Mod
  - entity: select.air_fryer_texture
    name: Textură
switches:
  - entity: switch.air_fryer_preheat
    name: Preîncălzire
  - entity: switch.air_fryer_auto_keep_warm
    name: Menține cald
actions:
  - entity: button.air_fryer_start_cook
    name: Start
    icon: mdi:play
    primary: true
  - entity: button.air_fryer_pause
    name: Pauză
    icon: mdi:pause
  - entity: button.air_fryer_cancel_cooking
    name: Anulează
    icon: mdi:stop
```

`shape` picks a flat illustration of the actual appliance instead of the generic
round dial: `air-fryer` (cylindrical body, vent slits, drawer handle) or
`rice-cooker` (domed lid, steam knob, side handles). The `primary` entity's value
is shown on the appliance's own digital display. Omit `shape` to fall back to the
generic round dial. `primary` is optional — when set it exposes +/- controls
(temperature or time, whatever numeric `number.*` entity you point it at).
`left_time` accepts a sensor in minutes or seconds (auto-converted). `selects`
render as native dropdowns bound to `select.*` entities, `switches` as toggle
chips, `actions` as equal-width buttons that call `button.press`.

## License

MIT
