# HVAC Priority Automation

Two Home Assistant automations that manage zone priority for a dual-zone HVAC system with a shared compressor (heat pump) and two thermostats in `heat_cool` mode — one for cooling, one for heating. When both zones call at the same time, the automation alternates priority by temporarily moving the waiting zone's setpoint, so the shared compressor serves one zone at a time instead of splitting its capacity between both.

| Automation | File | Acts on | Priority |
|---|---|---|---|
| HVAC Priority | `HVAC Priority Automation.yaml` | `hvac_action == 'cooling'` | Upstairs first (living room first for 2 h after returning home) |
| HVAC Priority Heating | `HVAC Priority Heating.yaml` | `hvac_action == 'heating'` | Living room first (fixed) |
| HVAC Nest Data Watchdog | `HVAC Nest Watchdog.yaml` | Freshness of the Nest data | — (support) |

Both priority automations run side by side all year; each one only acts on its own demand. The watchdog is optional but recommended (see below).

## Features

### Shared by both automations

- **Dual-demand cycle** — alternates zone priority while both zones are calling, with a 1-minute overlap between phases so the shared compressor never fully de-energizes
- **Dynamic baselines** — the setpoint is read from the thermostat at every run (cooling: `target_temp_high`; heating: `target_temp_low`); the other setpoint is preserved untouched
- **Eco guard** — skips `climate.set_temperature` on a zone in Nest eco, since the Nest API rejects setpoint changes in `MANUAL_ECO`
- **Manual override** — `input_boolean.hvac_priority_override` releases both zones; each automation restores only the zones it suppressed itself (own flags), so the two never overwrite each other's setpoints
- **Stuck suppression alert** — persistent notification if a suppression flag stays on after demand ends
- **Decimal temperature source** — physical Nest temperature sensors, with the thermostat's whole-degree `current_temperature` as fallback
- **Key-order-independent variables** — no `variables` block reads another key of the same block, so the config keeps working when a tool saves it with its keys reordered
- **Queued triggers** — `mode: queued`, `max: 2`: a trigger that arrives while a run is in progress waits (at most one) and re-evaluates the state as soon as the run ends, instead of being dropped
- **Single-zone entry guard** — if the other zone is already calling when a single-zone phase starts (both thermostats updated milliseconds apart), the run stops and the queued run enters the dual-demand cycle right away

### Nest data watchdog

A broken Nest event stream (for example, an invalid Pub/Sub topic) leaves the integration "loaded" with no error while every value freezes, and both priority automations then act on stale data. The watchdog fires when none of the two temperature sensors and two thermostats has reported anything for 3 hours: it posts a persistent notification (`hvac_nest_stale`) and reloads the Nest integration once. If the notification keeps coming back, check the Pub/Sub topic in the Google Device Access Console and reconfigure the Google Nest integration.

### Cooling

- **EMA-learned cooling rate** — each zone's rate is learned with an [Exponential Moving Average](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average) (alpha 0.2) and sets the phase duration: degrees over baseline ÷ rate, clamped to [3, 10] min upstairs and [2, 6] min living room
- **Solo-demand learning** — the rate is also sampled during single-zone events, which are far more frequent
- **Dynamic suppression** — the waiting zone is raised to `max(current + 1, baseline + 2)`, so it stops calling even when it has drifted well above its setpoint
- **Post-return swap** — living room goes first for 2 h after `input_boolean.occupancy_mode` turns on

### Heating

- **Fixed phases** — living room 10 min, upstairs 6 min (`lr_minutes` / `up_minutes`)
- **Heating rate measured, not used** — each zone's rate is tracked with the same EMA for observation; it does not drive phase durations
- **Suppression** — the waiting zone is lowered to `min(current − 1, baseline − 2)`
- **Anti-AUX guard** — a waiting zone already 2 °F or more below its baseline (`aux_guard_f`) is not suppressed: both zones heat together that phase. This keeps the gap at restore below the point where a Nest thermostat brings in second-stage or auxiliary heat
- **Event log** — the reason each single-zone phase ended, and each dual-demand start, are written to `input_text.hvac_priority_event_log` for review in History

## How It Works

| Scenario | Cooling | Heating |
|---|---|---|
| Only one zone calling | Setpoint restored to baseline, rate sampled | Same |
| Both zones calling | Upstairs (learned duration) → overlap → living room → repeat; living room first within 2 h of returning home | Living room (10 min) → overlap → upstairs (6 min) → repeat |
| Waiting zone far from its setpoint | Still suppressed, to `max(current + 1, baseline + 2)` | Not suppressed if 2 °F or more below baseline (anti-AUX) |
| Zone in eco | Setpoint changes skipped | Same |
| Manual override ON | Zones it suppressed are restored | Same |
| Suppression flag stuck | Persistent notification with diagnostic data | Same |


## Screenshots

![Home Assistant automation editor](docs/screenshots/ha-automation.png)
![EMA debug notification](docs/screenshots/ha-notification.png)

## Requirements

- Home Assistant 2026.x (tested on 2026.12)
- A dual-zone HVAC system with a shared compressor and two thermostats that stay in **`heat_cool` mode all year** (both automations use `target_temp_low` / `target_temp_high`)
- The following entities must exist in your HA instance:

**Climate entities**
- `climate.upstairs`
- `climate.living_room`

**Temperature sensors**
- `sensor.upstairs_temperature`
- `sensor.living_room_temperature`

**Input booleans** (create via HA Helpers)
- `input_boolean.hvac_priority_override` — shared
- `input_boolean.upstairs_suppression_active`, `input_boolean.living_room_suppression_active` — cooling
- `input_boolean.upstairs_heat_suppression_active`, `input_boolean.living_room_heat_suppression_active` — heating
- `input_boolean.occupancy_mode` — cooling post-return swap (your own presence logic sets it)

**Input numbers** (create via HA Helpers, range 0.05–2.0, step 0.01, start at 0.33)
- `input_number.upstairs_cooling_rate`, `input_number.living_room_cooling_rate`
- `input_number.upstairs_heating_rate`, `input_number.living_room_heating_rate`

**Input text** (create via HA Helpers, max length 255)
- `input_text.hvac_priority_event_log` — heating event log

## Installation

1. Create the helpers listed above via **Settings → Devices & Services → Helpers**, and set the four rate helpers to 0.33
2. For each file: **Settings → Automations → Create automation → ⋮ → Edit in YAML**, paste the file's content, and save
3. Adjust the entity names in the YAML if yours differ from the defaults
4. Heat pump with auxiliary (strip) heat: set **Heat Pump Balance** to **Max Savings** on both Nest thermostats. This is the main defense against auxiliary heat; the anti-AUX guard in the heating automation is a second layer


## Adapting to Your Setup

The entity names (`climate.upstairs`, `climate.living_room`, etc.) are the only things you need to change. Search and replace them in the YAML with your actual entity IDs.

The cooling EMA starts from `0.33 °F/min` and self-corrects after a few real cycles — no manual tuning required. In practice the learned rates can settle low enough that phase durations sit at their clamp limits.

Heating tuning lives at the top of `HVAC Priority Heating.yaml`, in the first `variables` block: `lr_minutes` (10), `up_minutes` (6) and `aux_guard_f` (2 °F).

Both automations post `persistent_notification` debug messages (IDs starting with `hvac_debug_` and `hvac_heat_debug_`). They are meant for validation and can be removed once you trust the behavior.

## Tech Stack

- Home Assistant YAML automations
- Jinja2 templating (native HA)
- No custom components or HACS dependencies

## Status

- **Cooling** — in production since July 2026 on a 2-zone Nest system with a shared heat pump.
- **Heating** — deployed December 2026; under validation through its first winter.

Tested on Home Assistant 2026.12.

## License

MIT
