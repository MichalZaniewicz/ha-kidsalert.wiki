## The alert language

You pick it when adding the integration. KidsAlert publishes every alert in **Polish** and **English**, and each language is its own integration entry: add the integration a second time to have both.

The language decides the alerts' titles and texts. The interface and the cards follow your Home Assistant language on their own.

## Options

Settings → Devices & services → KidsAlert → **Configure**:

| Option | Default | Range | What it does |
| --- | --- | --- | --- |
| Check for new alerts every | 10 min | 5-120 min | How often the alert list is fetched. A new alert is announced at most this long after it goes out. |
| Keep the danger sensor on for | 24 h | 1-168 h | How long the **Danger alert** binary sensor stays on after a danger alert. It turns off exactly when the window ends, not at the next check. |

Saving the options reloads the integration. Nothing is announced twice: the newest alert already seen is remembered across reloads and restarts.

Alerts are published a few times a month, so checking more often than every 10 minutes rarely helps. The five-minute minimum keeps the load on KidsAlert, a non-profit, small.
