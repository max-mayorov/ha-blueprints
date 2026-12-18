# Home Assistant blueprints

## ZHA – Philips Hue Dimmer Switch v2 (RWL022)

Short, double and long press for each of the four buttons, each action with its own optional conditions.

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmax-mayorov%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhue_dimmer_rwl022_zha.yaml)

Or import manually: Settings → Automations & Scenes → Blueprints → Import Blueprint, and paste:

```
https://github.com/max-mayorov/ha-blueprints/blob/main/blueprints/automation/hue_dimmer_rwl022_zha.yaml
```

Notes:
- A short press fires ~0.3 s after release (ZHA's double-press window).
- A long press fires once per hold.
- The automation handles one press at a time; put long-running actions in a script and start it with `script.turn_on`.
