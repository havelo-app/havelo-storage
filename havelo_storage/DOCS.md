# Havelo Storage

Keeps Havelo's favorites, views, cards and maps in sync across your devices,
and lets each person in your home keep their own. Your data stays on this Home
Assistant and is included in its backups.

## Connect your first device

1. Start the app.
2. In Havelo, open **Settings → Connections → Storage** and choose **Havelo
   Storage on your Home Assistant**. Havelo sets it up with the code the app
   posts to Home Assistant's notifications.

If Havelo can't read the notification, copy the code from it, choose **First
device? Use a setup invitation** and paste it. A code works once, for 10
minutes.

The app's **Log** also shows a setup QR code for each address in its
configuration (this Home Assistant's own name, such as `homeassistant.local`,
by default). If your devices reach Home Assistant another way, such as by IP
address or a tailnet name, add it there and restart the app for a new code.

After the first device, each new device shows an approval code that a
connected device approves.

## Connecting securely

Devices connect over HTTP on your local network. For HTTPS, put the port
behind `tailscale serve` or a reverse proxy with a trusted certificate, and use
that address.

## Connect an agent

An AI agent such as Claude Code can set up a dashboard for you: Favorites,
views, appearance, device cards and custom cards. In Havelo, open **Settings →
Connections → Storage → Agents** and choose **Connect an agent**, then copy
what Havelo shows into the agent; the token is shown once. The agent connects
to this app at `http://homeassistant.local:3210/mcp` (or the address your
devices use), so run it on a computer on the same network. It can do only what
its person can, and never controls devices.

## Updates

New versions appear under **Settings → Updates**. Keep the backup option on when
you update: a version that changes how data is stored upgrades it when the app
starts, and that backup is how you return to the earlier version.

## Backups

Home Assistant backups include this app's data. Restoring one brings the data
back as it was then; each device then rejoins and chooses how to combine any
newer changes it holds.

Uninstalling the app deletes its data. Take a backup first.
