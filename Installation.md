<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-kidsalert/main/docs/installation-banner.svg?v=0.1.4" alt="">
</p>

You need Home Assistant **2025.3 or newer** and [HACS](https://hacs.xyz/).

## Installing

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/MichalZaniewicz/ha-kidsalert` as category **Integration** (or open it straight in HACS with [this link](https://my.home-assistant.io/redirect/hacs_repository/?owner=MichalZaniewicz&repository=ha-kidsalert&category=integration)).
2. Download **KidsAlert**, then restart Home Assistant.
3. Settings → Devices & services → **Add integration** → search "KidsAlert" (or use [this link](https://my.home-assistant.io/redirect/config_flow_start/?domain=kidsalert)).
4. Pick the **language** of the alerts: Polish or English.

That's all: no account, no password, no API key. The alert feed is public.

The first start does not announce the alerts that are already published; from then on, every new alert is announced once. See [Events](Events).

### Without HACS

Download `kidsalert.zip` from the [latest release](https://github.com/MichalZaniewicz/ha-kidsalert/releases/latest), unpack it into `<config>/custom_components/kidsalert` and restart Home Assistant. You'll have to repeat this for every update.

## Updating

HACS shows an update when a new release is out. After updating, restart Home Assistant and reload the dashboard in your browser (on the Companion app, clear the frontend cache in its settings) so the new card version loads.

## Removing

Settings → Devices & services → KidsAlert → ⋮ → **Delete**, then remove KidsAlert in HACS and restart. The cards go away with the integration, so remove them from your dashboards first.

## After installing

- [Configuration](Configuration): how often to check, how long the danger sensor stays on.
- [Cards](Cards): add the alerts to a dashboard.
- [Notifications](Notifications): get alerts on your phone.
