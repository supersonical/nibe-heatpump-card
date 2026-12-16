# NIBE Heat Pump Card

[![HACS](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz) [![Validate](https://github.com/supersonical/nibe-heatpump-card/actions/workflows/validate.yml/badge.svg)](https://github.com/supersonical/nibe-heatpump-card/actions/workflows/validate.yml)

A futuristic, animated Lovelace card for NIBE heat pumps (S-series / myUplink / Modbus).

<p align="center"><img src="docs/screenshot.png" alt="NIBE Heat Pump Card showing compressor gauge, power, COP, price boost, hydronic loop, hot water and ventilation" width="420"></p>

> [!NOTE]
> This card has only been tested with a **NIBE S735** (connected through the NIBE Modbus integration).
> Other NIBE models will probably work if they expose similar sensors, but entity names and values may differ.
> Reports from other models are welcome in [issues](https://github.com/supersonical/nibe-heatpump-card/issues).

- Compressor frequency ring gauge (spins faster with Hz)
- Power used, COP (with efficiency bar) and average house temperature
- Animated hydronic loop: supply (BT2) / return (BT3) pipes coloured by temperature, flow (BF1) speed drives the animation
- Hot water tank (BT7 top / BT6 charging) with temperature-gradient fill, bubbles while charging hot water
- Ventilation: extract (BT21) / exhaust (BT20) air and heat recovered ΔT
- Status chip that re-themes the whole card (heating = orange, hot water = pink, cooling = cyan, off = grey)
- Heating curve and loop ΔT
- **Price boost panel**: shows when your Nordpool boost automation is active (glowing green, BOOST tag on the heating curve), on standby (with the cheap-heating plan), or disabled — plus the spot price on a min→max scale
- Tap any value to open its more-info dialog
- Visual editor (entity pickers) in the dashboard UI

## Install with HACS

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=supersonical&repository=nibe-heatpump-card&category=plugin)

1. Click the button above, or in HACS search for **NIBE Heat Pump Card**.
   (Until it's listed in the default store: HACS → ⋮ → **Custom repositories** → `https://github.com/supersonical/nibe-heatpump-card`, type **Dashboard**.)
2. Download, then reload the browser.

## Manual install

Copy `dist/nibe-heatpump-card.js` to `config/www/` and add it as a dashboard resource:
`/local/nibe-heatpump-card.js` (type: JavaScript module).

## Configuration

All entities default to the standard NIBE Modbus entity IDs, so the minimum config is:

```yaml
type: custom:nibe-heatpump-card
```

Full example:

```yaml
type: custom:nibe-heatpump-card
title: NIBE S735
max_frequency: 120   # Hz at full gauge
max_cop: 6           # COP at full bar
entities:
  status: sensor.priority_31029
  outdoor_temp: sensor.current_outdoor_temperature_bt1_30002
  heating_curve: number.heating_curve_climate_system_1_40027
  power: sensor.energy_log_current_power_consumption_32306
  cop: sensor.s735_nibe_cop
  compressor_freq: sensor.compressor_frequency_current_31047
  house_temp: sensor.average_tempratur_house
  hot_water_top: sensor.hot_water_top_bt7_30009
  hot_water_charging: sensor.hot_water_charging_bt6_30010
  supply_line: sensor.supply_line_bt2_30006
  return_line: sensor.return_line_bt3_30008
  flow: sensor.flow_sensor_bf1_30041
  extract_air: sensor.extr_air_bt21_30021
  exhaust_air: sensor.exh_air_bt20_30020
  # price boost (panel hides itself if neither of the first two exist)
  boost_automation: automation.heating_curve_cheap_electricity_boost_nordpool
  cheap_period: binary_sensor.nordpool_cheap_heating_period
  cheap_plan: sensor.nordpool_cheap_heating_plan
  price: sensor.nordpool_kwh_se3_sek_3_10_025
```

## Price boost setup (optional)

The price boost raises the heat pump's heating curve while electricity is cheap, so the house stores
heat when power costs little and coasts through expensive hours. The card only **shows** the boost;
the logic lives in Home Assistant as two template helpers and one automation.

| Panel state | When |
|---|---|
| **ACTIVE** (green, `BOOST` tag on the heating curve) | The automation is on and the cheap period is on |
| **STANDBY** (yellow, shows the plan) | The automation is on, but it isn't cheap right now |
| **OFF** (grey) | The automation is turned off |

If neither the automation nor the cheap-period sensor exists, the panel hides itself.

### What you need

- The [Nordpool](https://github.com/custom-components/nordpool) integration from HACS. The helpers read
  its `raw_today`, `raw_tomorrow` and `tomorrow_valid` attributes.
- A writable heating curve entity, e.g. `number.heating_curve_climate_system_1_40027` (NIBE Modbus).

### 1. Cheap period (binary sensor)

**Settings → Devices & services → Helpers → Create helper → Template → Template a binary sensor.**
Name it `Nordpool cheap heating period` and paste this as the state template. Set the price entity
and thresholds at the top to suit your area and tariff.

```jinja
{#- On while electricity is cheap enough to boost.
    A period starts on a slot below start_below and must last at least min_slots.
    It continues while the price stays at or below tolerate, or while a short spike above
    tolerate is followed by a cheap slot within lookahead slots.
    Once on, it stays on until the current slot breaks that rule (survives midnight). -#}
{%- set e = 'sensor.nordpool_kwh_se3_sek_2_10_025' -%}  {#- your Nordpool sensor -#}
{%- set start_below = 0.70 -%}  {#- price that starts a cheap period -#}
{%- set tolerate = 0.78 -%}     {#- price a running period tolerates -#}
{%- set lookahead = 12 -%}      {#- slots to look ahead past a spike -#}
{%- set min_slots = 12 -%}      {#- minimum period length in slots -#}
{%- set slots = (state_attr(e, 'raw_today') or []) + ((state_attr(e, 'raw_tomorrow') or []) if state_attr(e, 'tomorrow_valid') else []) -%}
{%- set v = slots | map(attribute='value') | list -%}
{%- set n = v | count -%}
{%- set t = now() -%}
{%- set ns = namespace(cur=-1, ok=[], inp=false, st=-1, on=false) -%}
{%- for i in range(n) -%}
  {%- if slots[i].start <= t < slots[i].end %}{% set ns.cur = i %}{% endif -%}
  {%- set ns.ok = ns.ok + [ v[i] <= tolerate or (v[i+1:i+1+lookahead] | select('lt', start_below) | list | count > 0) ] -%}
{%- endfor -%}
{%- for i in range(n + 1) -%}
  {%- if ns.inp and (i == n or not ns.ok[i]) -%}
    {%- if i - ns.st >= min_slots and ns.st <= ns.cur < i %}{% set ns.on = true %}{% endif -%}
    {%- set ns.inp = false -%}
  {%- endif -%}
  {%- if i < n and not ns.inp and v[i] < start_below %}{% set ns.inp = true %}{% set ns.st = i %}{% endif -%}
{%- endfor -%}
{{ ns.on or (this.state == 'on' and ns.cur >= 0 and ns.ok[ns.cur]) }}
```

Under **Advanced options**, set the availability template to
`{{ has_value('sensor.nordpool_kwh_se3_sek_2_10_025') }}` (your Nordpool sensor).

> **Slot length:** Nordpool now publishes 15-minute prices, so `min_slots: 12` and `lookahead: 12`
> both mean 3 hours. With hourly prices, use `3` for both.

### 2. Cheap heating plan (text sensor, optional)

Shown on the panel while the boost is on standby. Create another template helper,
**Template a sensor**, named `Nordpool cheap heating plan`, with the same variables:

```jinja
{#- Lists the coming cheap periods, or the longest cheap run if none qualifies. -#}
{%- set e = 'sensor.nordpool_kwh_se3_sek_2_10_025' -%}
{%- set start_below = 0.70 -%}{%- set tolerate = 0.78 -%}{%- set lookahead = 12 -%}{%- set min_slots = 12 -%}
{%- set slots = (state_attr(e, 'raw_today') or []) + ((state_attr(e, 'raw_tomorrow') or []) if state_attr(e, 'tomorrow_valid') else []) -%}
{%- set v = slots | map(attribute='value') | list -%}
{%- set n = v | count -%}
{%- set ns = namespace(ok=[], inp=false, st=-1, out=[], best=0, bst=-1) -%}
{%- for i in range(n) -%}
  {%- set ns.ok = ns.ok + [ v[i] <= tolerate or (v[i+1:i+1+lookahead] | select('lt', start_below) | list | count > 0) ] -%}
{%- endfor -%}
{%- for i in range(n + 1) -%}
  {%- if ns.inp and (i == n or not ns.ok[i]) -%}
    {%- set endt = slots[i-1].end -%}
    {%- if i - ns.st >= min_slots and endt > now() -%}
      {%- set ns.out = ns.out + [ slots[ns.st].start.strftime('%a %H:%M') ~ '-' ~ endt.strftime('%H:%M') ] -%}
    {%- endif -%}
    {%- if i - ns.st > ns.best %}{% set ns.best = i - ns.st %}{% set ns.bst = ns.st %}{% endif -%}
    {%- set ns.inp = false -%}
  {%- endif -%}
  {%- if i < n and not ns.inp and v[i] < start_below %}{% set ns.inp = true %}{% set ns.st = i %}{% endif -%}
{%- endfor -%}
{%- if ns.out -%}{{ ns.out | join(', ') }}
{%- elif ns.bst >= 0 -%}None (longest cheap run {{ (ns.best / 4) | round(2) }} h from {{ slots[ns.bst].start.strftime('%a %H:%M') }})
{%- else -%}None{%- endif -%}
```

With hourly prices, change `ns.best / 4` to `ns.best` so the hours come out right.

### 3. Boost automation

**Settings → Automations & scenes → Create automation → ⋮ → Edit in YAML**, then paste and adjust
`normal_value`, `boost_value` and `curve`:

```yaml
alias: "Heating curve: cheap electricity boost (Nordpool)"
description: >-
  Raises the heating curve from normal_value to boost_value during cheap Nordpool periods
  and back again when the period ends. A curve set by hand to any other value is left alone.
mode: queued
variables:
  normal_value: 4
  boost_value: 6
  curve: number.heating_curve_climate_system_1_40027
triggers:
  - trigger: state
    entity_id: binary_sensor.nordpool_cheap_heating_period
    to: ["on", "off"]
  - trigger: homeassistant
    event: start
actions:
  - choose:
      - alias: "Cheap period: raise to boost value"
        conditions:
          - condition: state
            entity_id: binary_sensor.nordpool_cheap_heating_period
            state: "on"
          - condition: template
            value_template: "{{ states(curve) | float(-1) == normal_value }}"
        sequence:
          - action: number.set_value
            target:
              entity_id: number.heating_curve_climate_system_1_40027
            data:
              value: "{{ boost_value }}"
      - alias: "Not cheap: back to normal value"
        conditions:
          - condition: state
            entity_id: binary_sensor.nordpool_cheap_heating_period
            state: "off"
          - condition: template
            value_template: "{{ states(curve) | float(-1) == boost_value }}"
        sequence:
          - action: number.set_value
            target:
              entity_id: number.heating_curve_climate_system_1_40027
            data:
              value: "{{ normal_value }}"
```

The automation only changes the curve when it's at the expected value, so if you set the curve by hand
(say to 5), it leaves your setting alone until you put it back.

### 4. Point the card at them

If you used the names above, the card finds them on its own. Otherwise set them in the card config
(or the visual editor):

```yaml
entities:
  boost_automation: automation.heating_curve_cheap_electricity_boost_nordpool
  cheap_period: binary_sensor.nordpool_cheap_heating_period
  cheap_plan: sensor.nordpool_cheap_heating_plan   # optional
  price: sensor.nordpool_kwh_se3_sek_3_10_025      # optional, shows the spot price scale
```

## Development

Open `preview.html` through any static server (e.g. `python3 -m http.server`) to see the card with mock data.

## License

MIT
