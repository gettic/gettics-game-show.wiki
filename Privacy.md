# Privacy

The hub has no accounts, no tracking, no ads and no analytics.

**Without a LAN cable, nothing leaves the hub.** The buzzers and phones use the hub's own Wi-Fi, which has no
internet.

## With a LAN cable that has internet

The hub contacts only these:

| What | When |
|---|---|
| GitHub (`api.github.com` and the project's release downloads) | Only when the host presses "Check for updates" |
| Anthropic (`api.anthropic.com`) | Only when the host has saved their own key and uses "Make it with AI" |
| An internet time server | To set the clock (the Pi has no clock battery, and updates need the right date) |

Nothing else. The show screen's browser runs with Google's background services switched off: no background
networking, component updates, sync, translate, safe-browsing checks, or crash and usage reports.

## Keeping it all offline

Don't press the update button, don't save an AI key, or just leave the LAN cable out.

## Your AI key

If you save an Anthropic API key, it's kept only on the hub. It's never put in downloaded quizzes, it's shown only
as a short hint, and you can remove it.
