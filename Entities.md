Every entry creates one **KidsAlert** service device with three entities. Their IDs follow your Home Assistant language when the integration is added. The examples use English with Polish alerts (`kidsalert_pl_…`); in a Polish Home Assistant they are `sensor.kidsalert_pl_ostatni_alert`, `binary_sensor.kidsalert_pl_alert_o_zagrozeniu` and `event.kidsalert_pl_nowy_alert`.

## Latest alert

`sensor.kidsalert_pl_latest_alert`: the title of the newest alert (up to 255 characters).

| Attribute | Example | |
| --- | --- | --- |
| `alert_id` | `177` | KidsAlert's id of the alert |
| `is_danger` | `true` | KidsAlert marked it as a danger |
| `is_sensitive` | `false` | The image may be distressing |
| `image` | `https://kidsalert.pl/media/alerts/….jpeg` | Full image |
| `thumbnail` | `https://kidsalert.pl/media/alerts/….200x200_q85.jpg` | 200×200 thumbnail |
| `sent_at` | `2026-10-08T15:00:51+02:00` | When the alert went out |
| `language` | `pl` | Language of this entry |

The full text is not an attribute, to keep the recorder small. It is in the [event](Events) and in the [cards](Cards).

## Danger alert

`binary_sensor.kidsalert_pl_danger_alert` (device class *safety*): **on** while the newest danger alert is younger than the window set in [Configuration](Configuration), 24 hours by default.

| Attribute | |
| --- | --- |
| `alert_id`, `title`, `sent_at` | The danger alert keeping it on, or `null` |
| `window_hours` | The configured window |

## New alert

`event.kidsalert_pl_new_alert`: an [event entity](https://www.home-assistant.io/integrations/event/) triggered once for every new alert. Its state is the time of the last one; its event type is `danger_alert` or `alert`. The attributes are listed in [Events](Events).
