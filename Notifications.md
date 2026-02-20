# Notifications

Docker-Sentinel can deliver notifications through multiple channels. Channels are configured in Settings > Notifications and can have independent event filters.

---

## Providers

| Provider | Required Settings | Legacy Environment Variables |
| -------- | ----------------- | ---------------------------- |
| Gotify | Server URL, application token | `SENTINEL_GOTIFY_URL`, `SENTINEL_GOTIFY_TOKEN` |
| Slack | Incoming webhook URL | — |
| Discord | Webhook URL | — |
| Ntfy | Server URL, topic, priority | — |
| Telegram | Bot token, chat ID | — |
| Pushover | Application token, user key | — |
| Webhook | URL, optional custom headers | `SENTINEL_WEBHOOK_URL`, `SENTINEL_WEBHOOK_HEADERS` |
| Log | Built-in; always active | — |

Legacy environment variables are supported for backwards compatibility. Settings configured via the UI take precedence.

Multiple channels of the same provider type can be added (e.g. two Discord webhooks pointing to different channels).

---

## Event Types

| Event | When fired |
| ----- | ---------- |
| `update_available` | A newer image is found for a tracked container |
| `update_started` | An update pull and restart has begun |
| `update_succeeded` | The container restarted successfully with the new image |
| `update_failed` | The update attempt failed |
| `rollback_succeeded` | A rollback completed successfully |
| `rollback_failed` | A rollback attempt failed |
| `container_state` | A container's running state changed (started/stopped) |
| `digest` | A daily digest report was sent |

Each channel can be configured to receive any subset of these events. Unselected events are silently dropped for that channel.

---

## Notification Modes

Per-container notification mode controls how often notifications fire for a given container. The global default applies unless a container has an override.

| Mode | Behaviour |
|------|-----------|
| Immediate + summary | Notify on every event; also include in digest |
| Every scan | Send a notification each time the scanner detects an available update (even if already known) |
| Summary only | Suppress per-event notifications; include only in the daily digest |
| Silent | No notifications sent for this container |

Modes are set globally per container in the Container Detail page or managed in bulk under Settings > Per-Container Overrides.

---

## Daily Digest

The digest is a consolidated report of all pending and recent updates, sent at a scheduled time.

| Setting | Default | Description |
|---------|---------|-------------|
| Enabled | false | Toggle digest delivery |
| Time | 09:00 | Local time of day for delivery |
| Frequency | Daily | How often the digest fires |

Trigger a digest immediately (without waiting for the schedule) via `POST /api/digest/trigger`.

A dismissible banner appears on the Dashboard when a digest is pending. Dismiss it via `POST /api/digest/banner/dismiss`.

---

## Deduplication

Sentinel tracks which update notifications have been sent and suppresses re-alerts for the same image version. This prevents repeated notifications if a container restarts without a version change.

To clear the deduplication state and allow alerts to fire again for currently-known versions:

```http
DELETE /api/notify-states
```

This is useful after silencing a channel temporarily and wanting to re-notify on return.

---

## Per-Container Overrides

Individual containers can override the global notification mode. Set from:

- **Container Detail page** — notification mode selector
- **Settings > Per-Container Overrides** — table view of all overrides
- **API** — `POST /api/containers/{name}/notify-pref`

Request body:

```json
{
  "mode": "immediate | every_scan | summary | silent"
}
```

View all current overrides: `GET /api/settings/container-notify-prefs`

---

## Adding a Channel

1. Go to **Settings > Notifications**.
2. Click **Add Channel**.
3. Select provider and fill in the required credentials.
4. Select which events the channel should receive.
5. Click **Test** to send a test notification before saving.
6. Click **Save**.

Channels can be edited and deleted from the same list. The **Test** button is available on existing channels without needing to re-save first.
