<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-kidsalert/main/docs/notifications-banner.svg?v=0.1.3" alt="">
</p>

## The blueprint

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-kidsalert%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkidsalert%2Fnotify_new_alert.yaml)

**KidsAlert - notify about new alerts** sends a notification for every new alert, with the image and the first lines of the text.

| Input | Default | |
| --- | --- | --- |
| KidsAlert event entity | | The *New alert* entity of the entry to follow |
| Notify action | `notify.notify` | E.g. `notify.mobile_app_pixel_9`, or a group such as `notify.family` |
| Only danger alerts | off | Skip the alerts KidsAlert didn't mark as a danger |
| Attach the alert image | on | Shows the image in the notification (Companion app) |
| Text length | 200 | Characters of the alert text; 0 sends the title only |
| Open on tap | empty | A dashboard path, e.g. `/lovelace/kids` |

The title is **⚠️ KidsAlert** for danger alerts and **KidsAlert** for the rest. Notifications about the same alert replace each other (`tag`) and are grouped together on Android (`group`).

## Pushbullet

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-kidsalert%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkidsalert%2Fnotify_pushbullet.yaml)

**KidsAlert - push new alerts to Pushbullet** sends the whole alert, with the image, to Pushbullet. It needs the [Pushbullet integration](https://www.home-assistant.io/integrations/pushbullet/) set up first.

| Input | Default | |
| --- | --- | --- |
| KidsAlert event entity | | The *New alert* entity of the entry to follow |
| Pushbullet notify action | `notify.pushbullet` | The action your Pushbullet integration created |
| Targets | empty | Comma-separated, e.g. `device/Pixel 9, channel/family, email/me@example.com`. Empty pushes to all your devices |
| Only danger alerts | off | Skip the alerts KidsAlert didn't mark as a danger |
| Attach | The alert image | The image, a link, or nothing. Pushbullet can't send both a file and a link in one push |
| Link | empty | With *A link*: where it points. Empty links the alert on kidsalert.pl, which opens the KidsAlert app on a phone that has it |
| Full text | on | Send the whole alert text |
| Text length | 500 | With *Full text* off: characters of the alert text; 0 sends the title only |

The push title is **KidsAlert: *alert title***, with ⚠️ in front for danger alerts.

## Your own automations

Turn a light red when a danger alert goes out:

```yaml
triggers:
  - trigger: state
    entity_id: binary_sensor.kidsalert_pl_danger_alert
    to: "on"
actions:
  - action: light.turn_on
    target:
      entity_id: light.hallway
    data:
      rgb_color: [255, 60, 60]
```

Announce danger alerts on a speaker, using the bus event:

```yaml
triggers:
  - trigger: event
    event_type: kidsalert_new_alert
    event_data:
      is_danger: true
actions:
  - action: tts.speak
    target:
      entity_id: tts.home_assistant_cloud
    data:
      media_player_entity_id: media_player.kitchen
      message: "KidsAlert: {{ trigger.event.data.title }}"
```

A notification with the text, from the event entity:

```yaml
triggers:
  - trigger: state
    entity_id: event.kidsalert_pl_new_alert
    not_from: unavailable
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.state not in ['unavailable', 'unknown'] }}"
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: "{{ trigger.to_state.attributes.title }}"
      message: "{{ trigger.to_state.attributes.content[:200] }}"
      data:
        image: "{{ trigger.to_state.attributes.image }}"
```

`not_from: unavailable` keeps restarts and reloads from looking like a new alert. Every field is listed in [Events](Events).
