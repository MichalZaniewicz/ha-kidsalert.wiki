<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-kidsalert/main/docs/cards-banner.svg?v=0.1.4" alt="">
</p>

Both cards come with the integration: there is nothing to download from HACS and no dashboard resource to add. Edit a dashboard → **Add card** → search **KidsAlert**. Both have a visual editor and work without any options.

The integration keeps one small entry among your dashboard resources (Settings → Dashboards → ⋮ → Resources), starting with `/* kidsalert-loader */`. It loads the cards on a dashboard opened while Home Assistant restarts. Leave it there; it goes away when you delete the integration.

![The two cards](https://raw.githubusercontent.com/MichalZaniewicz/ha-kidsalert/main/docs/images/cards.png?v=0.1.4)

<sub>Screenshots show made-up demo alerts.</sub>

## Latest alert

```yaml
type: custom:kidsalert-card
```

The newest alert with its image, a **Danger** badge and a red edge for danger alerts, and when it went out.

| Option | Default | |
| --- | --- | --- |
| `entity` | the first KidsAlert sensor | The *Latest alert* sensor of the entry (language) to show |
| `title` | none | Card header |
| `show_image` | `true` | Show the image |
| `blur_sensitive` | `true` | Blur the image of a sensitive alert |

## Alert list

```yaml
type: custom:kidsalert-list-card
count: 8
only_danger: false
```

The most recent alerts with thumbnails, newest first, danger alerts marked.

| Option | Default | |
| --- | --- | --- |
| `entity` | the first KidsAlert sensor | The *Latest alert* sensor of the entry (language) to show |
| `title` | `KidsAlert` | Card header; an empty title hides the header |
| `count` | `5` | How many alerts, 1-30 |
| `only_danger` | `false` | Only danger alerts |
| `show_thumbnails` | `true` | Show thumbnails |
| `blur_sensitive` | `true` | Blur thumbnails of sensitive alerts |

## The alert dialog

Tap any alert in either card to read it:

![Alert details dialog](https://raw.githubusercontent.com/MichalZaniewicz/ha-kidsalert/main/docs/images/dialog.png?v=0.1.4)

- The small image opens full size; tap it again to close. A sensitive image is revealed first.
- A video, when the alert has one, plays from the **▶ Video** button.
- Links open in a new tab. The text comes from an external server, so it is rebuilt from an allowlist of safe tags before display: scripts, frames, inline handlers and non-web links are dropped.
- Close with ×, Esc, or a tap outside.

## Language and theme

Labels and dates follow your Home Assistant language (Polish or English; anything else falls back to English) and your light or dark theme. The alerts' own titles and texts are in the entry's language, see [Configuration](Configuration).

## Example: a dashboard view

```yaml
type: sections
title: Kids Alert
sections:
  - type: grid
    cards:
      - type: heading
        heading: Latest alert
      - type: custom:kidsalert-card
      - type: tile
        entity: binary_sensor.kidsalert_pl_danger_alert
        grid_options:
          columns: 6
      - type: tile
        entity: event.kidsalert_pl_new_alert
        grid_options:
          columns: 6
  - type: grid
    cards:
      - type: heading
        heading: Recent alerts
      - type: custom:kidsalert-list-card
        title: ""
        count: 8
```
