## Where the alerts come from

The KidsAlert mobile app reads a public, read-only feed at `https://kidsalert.pl`. This integration reads the same two endpoints:

| Request | When |
| --- | --- |
| `GET /alerts/?lang=pl` | Every check (10 minutes by default): the list of alerts with titles, images and flags |
| `GET /alerts/<id>/?lang=pl` | Only for a new alert (for the event's text), and when a card opens an alert |

No account, token or personal data is involved, and nothing is sent to KidsAlert. The app's push notifications go through Firebase and are not used here; see [Known limitations](Known-limitations).

## Spotting new alerts

After each check the integration compares alert ids with the newest one it has seen, stored in Home Assistant's `.storage`. Anything newer is announced, oldest first, at most ten at a time. The first run only stores the newest id. That is why a restart neither repeats nor loses alerts.

A new alert's full text is fetched once, turned into plain text for the event, and kept in memory for an hour for the cards.

## The danger sensor

A danger alert switches the binary sensor on from the moment it went out for the configured window. A timer turns it off exactly when the window ends, without waiting for the next check.

## The cards

The integration serves `kidsalert-card.js` itself and adds it to every dashboard page, with the version in the URL so browsers pick up an update. The cards don't read the list from entity attributes: they ask the integration over Home Assistant's WebSocket connection (`kidsalert/alerts`, `kidsalert/alert`), which answers from memory. Several cards on one page share one request.

Images and videos load in your browser straight from `kidsalert.pl`, as they do in the app.

The alert text is HTML from an external server. Before display, the cards rebuild it from scratch with only safe tags (paragraphs, lists, emphasis, headings, links, images over https) and drop everything else, including scripts, frames and inline event handlers. Links written as plain text become clickable.
