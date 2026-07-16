# HVAC Priority Automation

A Home Assistant automation that manages zone priority for dual-zone heat/cool HVAC systems. When both zones call for cooling simultaneously, it alternates suppression so the shared compressor serves each zone in sequence — preventing thermal runaway in the priority zone while keeping the other within tolerance.

Cooling durations are not fixed: the automation learns each zone's cooling rate via an [Exponential Moving Average (EMA)](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average) and uses it to estimate how long each priority phase should last.

## Features

- **Dual-demand cycle** — alternates zone priority when both zones call for cooling at the same time
- **EMA-learned cooling rate** — estimates cooling duration per zone from real temperature measurements; updates after every cycle
- **Solo-demand learning** — also captures cooling rate during single-zone events (far more frequent), maximizing sample frequency
- **Dynamic baselines** — reads `target_temp_high` at runtime; no hardcoded setpoints
- **Manual override** — `input_boolean.hvac_priority_override` releases both zones immediately
- **Stuck suppression guard** — detects and alerts if a suppression flag stays active after cooling ends
- **Overlap buffer** — 1-minute shared compressor overlap between phases prevents unnecessary de-energization

## How It Works

| Scenario | Behavior |
|---|---|
| Only one zone cooling | Full setpoint restored, cooling rate measured |
| Both zones cooling | Alternating priority cycle: Upstairs first → overlap → Downstairs → repeat |
| Manual override ON | Both zones restored to baseline immediately |
| Suppression stuck | HA persistent notification with diagnostic data |


## Screenshots

![Home Assistant automation editor](docs/screenshots/ha-automation.png)
![EMA debug notification](docs/screenshots/ha-notification.png)

## Requirements

- Home Assistant (any recent version)
- A dual-zone heat/cool HVAC system with two thermostats
- The following entities must exist in your HA instance:

**Climate entities**
- `climate.upstairs`
- `climate.living_room`

**Temperature sensors**
- `sensor.upstairs_temperature`
- `sensor.living_room_temperature`

**Input booleans** (create via HA Helpers)
- `input_boolean.hvac_priority_override`
- `input_boolean.upstairs_suppression_active`
- `input_boolean.living_room_suppression_active`

**Input numbers** (create via HA Helpers, range 0.05–2.0, step 0.01)
- `input_number.upstairs_cooling_rate`
- `input_number.living_room_cooling_rate`

## Installation

1. Copy `HVAC Priority Automation.yaml` to your Home Assistant config folder
2. Create the Helper entities listed above via **Settings → Devices & Services → Helpers**
3. Import the automation via **Settings → Automations → ⋮ → Import from YAML**
4. Adjust the entity names in the YAML if yours differ from the defaults


## Adapting to Your Setup

The entity names (`climate.upstairs`, `climate.living_room`, etc.) are the only things you need to change. Search and replace them in the YAML with your actual entity IDs.

The EMA learning starts from a default cooling rate of `0.33°F/min`. It self-corrects after a few real cycles — no manual tuning required.

## Tech Stack

- Home Assistant YAML automation
- Jinja2 templating (native HA)
- No custom components or HACS dependencies

## Status

Active — running in production on a 2-zone Nest system. Tested on HA 2024.x+.

## License

MIT
