## The cards are missing from "Add card"

The cards are added to dashboards when the integration starts. Reload the page in your browser; on the Companion app, clear the frontend cache in its settings. If they're still missing, check that the integration is loaded (Settings → Devices & services → KidsAlert).

## A card shows "Configuration error" after a restart

The dashboard was opened while Home Assistant was starting, before the integration served the cards. Since 0.1.4 the cards appear on their own once Home Assistant has started. If they don't, check that the `/* kidsalert-loader */` entry is still in Settings → Dashboards → ⋮ → Resources; restarting Home Assistant adds it back. If your resources are managed in YAML, the loader can't be added: reload the page once Home Assistant has started.

## A card says "KidsAlert integration not found"

The integration isn't set up, or the card's `entity` points at a sensor that no longer exists. Open the card editor and pick the *Latest alert* sensor again.

## A card shows an old version after an update

Restart Home Assistant after updating in HACS, then reload the browser. The card's URL carries the version, so the restart is what makes browsers fetch the new one.

## No notification for a new alert

- Check the automation's trace (Settings → Automations & scenes → the automation → Traces).
- With *Only danger alerts* on, regular alerts are skipped on purpose.
- An alert arrives up to one check interval after it goes out. See [Configuration](Configuration).

## Diagnostics

Settings → Devices & services → KidsAlert → ⋮ → **Download diagnostics**. It holds your options, the polling state and the five newest alerts, all public data. Attach it to [a bug report](https://github.com/MichalZaniewicz/ha-kidsalert/issues/new/choose).

## Debug logs

Settings → Devices & services → KidsAlert → ⋮ → **Enable debug logging**, reproduce the problem, then disable it to download the log. Or in `configuration.yaml`:

```yaml
logger:
  logs:
    custom_components.kidsalert: debug
```
