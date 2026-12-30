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

## ZHA – Philips Hue Dimmer Switch v2 (RWL022) as a media player remote

| Button | Press | Double press | Hold |
| --- | --- | --- | --- |
| On | Play / pause | Previous track | Your actions |
| Brighten | Volume up | Volume up, two steps | Your actions |
| Dim | Volume down | Volume down, two steps | Your actions |
| Off / Hue | Play / pause | Next track | Your actions |

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmax-mayorov%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhue_dimmer_rwl022_zha_media_player.yaml)

Or import manually:

```
https://github.com/max-mayorov/ha-blueprints/blob/main/blueprints/automation/hue_dimmer_rwl022_zha_media_player.yaml
```

Hold actions that start a playlist, one for each source:

```yaml
# Music Assistant
- action: music_assistant.play_media
  target:
    entity_id: media_player.my_speaker_music_assistant
  data:
    media_id: My playlist
    media_type: playlist
    enqueue: replace

# Sonos: the title of a playlist saved in Sonos
- action: media_player.play_media
  target:
    entity_id: media_player.my_speaker_sonos
  data:
    media_content_type: playlist
    media_content_id: My playlist
```

Notes:
- The volume step is 5% by default. Quick presses add up: three presses are three steps.
- A press takes effect ~0.3 s after release (ZHA's double-press window). A long press fires once per hold.
- The automation handles one press at a time; put long-running actions in a script and start it with `script.turn_on`.

## ZHA – Philips Hue Tap Dial Switch (RDM002)

The dial controls brightness or volume, and the last pressed button decides of what: each button has its own lights and/or media players. Short, double and long press for each of the four buttons, each action with its own optional conditions.

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmax-mayorov%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhue_tap_dial_rdm002_zha.yaml)

Or import manually:

```
https://github.com/max-mayorov/ha-blueprints/blob/main/blueprints/automation/hue_tap_dial_rdm002_zha.yaml
```

Before creating the automation, add a **Dropdown** helper (Settings → Devices & services → Helpers) with four options, one per button in order. Use one helper per tap dial.

Notes:
- Any press of a button with dial targets switches the dial to that button. A button without targets leaves the dial mode alone.
- A short press fires ~0.3 s after release (ZHA's double-press window). A long press fires once per hold.
- Runs are queued, and anything that waited more than 2 s is dropped. Put long-running actions in a script and start it with `script.turn_on`, otherwise the dial does not respond meanwhile.
