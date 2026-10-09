Every new alert is announced twice, so you can use whichever suits your automation: as a trigger of the **New alert** event entity, and as a `kidsalert_new_alert` event on the bus.

## When an alert counts as new

- The integration remembers the newest alert id it has seen, across restarts.
- On the very first start nothing is announced: the existing alerts are the backlog, not news.
- Alerts published while Home Assistant was off are announced when it starts, oldest first, up to the ten newest.
- An alert is announced once. Editing it on KidsAlert's side later does not announce it again.

## `kidsalert_new_alert`

```yaml
event_type: kidsalert_new_alert
data:
  config_entry_id: 01J…
  alert_id: 177
  title: "TO NIE JEST CHALLENGE - ale jest gra..."
  content: "Stanowisko KidsAlert jest jednoznaczne: CHALLENGE NIE MA!
…"
  is_danger: true
  is_sensitive: false
  image: https://kidsalert.pl/media/alerts/….jpeg
  thumbnail: https://kidsalert.pl/media/alerts/….200x200_q85.jpg
  sent_at: "2026-10-08T15:00:51.947675+02:00"
```

| Field | |
| --- | --- |
| `config_entry_id` | The entry (language) that saw it |
| `alert_id` | KidsAlert's id |
| `title` | Title in the entry's language |
| `content` | The whole text without HTML: paragraphs separated by a blank line, list items as •, link addresses kept in brackets |
| `is_danger`, `is_sensitive` | KidsAlert's flags |
| `image`, `thumbnail` | Image URLs, or `null` |
| `sent_at` | When it went out |

## The event entity

`event.kidsalert_pl_new_alert` carries the same fields as attributes (without `config_entry_id`), and its `event_type` attribute is `danger_alert` or `alert`. The `content` attribute is available to automations but not written to the history database, so long texts don't grow it. In the automation editor, choose **Entity → State** on the event entity, or use the [blueprint](Notifications).
