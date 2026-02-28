# Notifications

Docker-Sentinel delivers notifications through multiple channels. Channels are configured in Settings > Notifications and support independent per-event filtering.

![Notification Settings](images/08-settings-notifications.png)

---

## Providers

| Provider  | Required Settings                  | Notes                              |
|-----------|------------------------------------|------------------------------------|
| Gotify    | Server URL, application token      | Self-hosted push notifications     |
| Slack     | Incoming webhook URL               | Uses Slack webhook API             |
| Discord   | Webhook URL                        | Uses Discord webhook API           |
| Ntfy      | Server URL, topic, priority        | Self-hosted or ntfy.sh             |
| Telegram  | Bot token, chat ID                 | Uses Telegram Bot API              |
| Pushover  | App token, user key                | Push notifications to devices      |
| Email/SMTP | Host, port, TLS, from, to, credentials | Standard SMTP email delivery  |
| MQTT      | Broker URL, topic, credentials     | Publish events to MQTT broker      |
| Apprise   | Apprise server URL                 | Integration with 100+ services via [Apprise](https://github.com/caronc/apprise) |
| Webhook   | URL, optional custom headers       | Generic JSON POST                  |

Multiple channels of the same provider type can be added (e.g. two Discord webhooks targeting different channels).

### Legacy Environment Variables

| Variable                   | Provider |
|----------------------------|----------|
| `SENTINEL_GOTIFY_URL`      | Gotify   |
| `SENTINEL_GOTIFY_TOKEN`    | Gotify   |
| `SENTINEL_WEBHOOK_URL`     | Webhook  |
| `SENTINEL_WEBHOOK_HEADERS` | Webhook  |

These remain supported for backwards compatibility. The web UI is recommended for new setups.

### Home Assistant MQTT Discovery

When using the MQTT provider, enable Home Assistant discovery to create native update entities in Home Assistant. Each monitored container appears as an `update` entity with:

- Current and latest version displayed
- Update badge in the Home Assistant sidebar
- Install button to trigger updates from Home Assistant

Configure discovery via the MQTT channel settings in the web UI. Requires an MQTT broker accessible by both Sentinel and Home Assistant.

---

## Customisable Templates

Notification messages use Go `text/template` syntax. Each event type has a default template that can be overridden from **Settings > Notifications > Message Templates**.

Available template variables include container name, old version, new version, timestamp, and outcome. Use the **Preview** button to test templates before saving. **Reset to Default** restores the built-in template for any event type.

Providers that support Markdown (Telegram, ntfy) receive Markdown-formatted messages by default.

---

## Event Types

| Event               | When fired                                               |
|---------------------|----------------------------------------------------------|
| `update_available`  | A newer image is found for a tracked container           |
| `update_started`    | An update pull and restart has begun                     |
| `update_succeeded`  | The container restarted successfully with the new image  |
| `update_failed`     | The update attempt failed                                |
| `rollback_succeeded`| A rollback completed successfully                        |
| `rollback_failed`   | A rollback attempt failed                                |
| `container_state`   | A container's running state changed (started/stopped)    |

Each channel can be configured to receive any subset of these events. Unselected events are silently dropped for that channel.

---

## Notification Modes

Controls how often notifications fire per container. The global default applies unless a container has an override.

| Mode                | Behaviour                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------|
| Immediate + summary | Alert when an update is detected; include in digest. Deduplication prevents re-alerting.   |
| Every scan          | Alerts every scan an update is found, even if already notified. No digest.                 |
| Summary only        | No immediate alerts — include in the daily digest only.                                    |
| Silent              | No notifications for this container.                                                       |

Set globally from Settings > Notification Behaviour, or per-container from the container detail page or Settings > Per-Container Overrides.

---

## Daily Digest

Consolidated report of all pending updates sent at a scheduled time.

| Setting   | Default | Description                      |
|-----------|---------|----------------------------------|
| Enabled   | false   | Toggle digest delivery           |
| Time      | 09:00   | Local time of day for delivery   |
| Frequency | Daily   | How often the digest fires       |

Trigger a digest immediately without waiting for the schedule:

```http
POST /api/digest/trigger
```

A dismissible banner appears on the Dashboard when updates are pending. Dismiss it:

```http
POST /api/digest/banner/dismiss
```

---

## Deduplication

Sentinel tracks which update notifications have been sent and suppresses re-alerts for the same image version. This prevents repeated notifications if a container restarts without a version change.

To clear deduplication state and allow alerts to fire again for currently-known versions:

```http
DELETE /api/notify-states
```

Useful after temporarily silencing a channel and wanting to re-notify on return.

---

## Adding a Channel

1. Go to **Settings > Notifications**.
2. Click **Add Channel**.
3. Select provider and fill in the required credentials.
4. Select which events the channel should receive.
5. Click **Test** to send a test notification before saving.
6. Click **Save**.

Channels can be edited and deleted from the same list. The **Test** button is available on existing channels without re-saving.

---

## Per-Container Overrides

Set from:

- **Container Detail page** — notification mode selector
- **Settings > Per-Container Overrides** — table view of all overrides
- **API** — `POST /api/containers/{name}/notify-pref`

Request body:

```json
{
  "mode": "immediate | every_scan | summary | silent"
}
```

View all current overrides:

```http
GET /api/settings/container-notify-prefs
```
