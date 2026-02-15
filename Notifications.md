# Notifications

Docker-Sentinel supports seven notification providers with per-event filtering, per-container overrides, smart deduplication, and a configurable daily digest.

![Settings - Notifications](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/settings-notifications.png)

## Providers

### Adding a Notification Channel

1. Navigate to **Settings > Notification Channels**
2. Click **Add Channel**
3. Select the provider type
4. Enter the required settings (see table below)
5. Choose which [event types](#event-types) to receive
6. Click **Test** to send a test notification and verify the configuration
7. Click **Save**

You can add multiple channels of the same type (e.g. two Slack webhooks for different channels) and configure different event filters for each.

### Required Settings by Provider

| Provider | Required Settings | Notes |
|----------|-------------------|-------|
| **Gotify** | Server URL, application token | Self-hosted push notification server |
| **Slack** | Incoming webhook URL | Create via Slack App > Incoming Webhooks |
| **Discord** | Webhook URL | Create via Server Settings > Integrations > Webhooks |
| **Ntfy** | Server URL, topic, priority | Works with ntfy.sh or self-hosted ntfy |
| **Telegram** | Bot token, chat ID | Create bot via @BotFather, get chat ID via @userinfobot |
| **Pushover** | Application token, user key | Register app at pushover.net |
| **Webhook** | URL, optional custom headers | Generic HTTP POST with JSON payload |

## Event Types

Each notification channel can independently filter which events it receives:

| Event | When Triggered |
|-------|----------------|
| `update_available` | New image version detected during a scan |
| `update_started` | Update process has begun (container stop) |
| `update_succeeded` | Update completed and passed health checks |
| `update_failed` | Update failed (image pull error, creation error, health check failure) |
| `rollback_succeeded` | Container rolled back to previous snapshot successfully |
| `rollback_failed` | Rollback itself failed (requires manual intervention) |
| `container_state` | Container started or stopped unexpectedly |

Configure event filters per channel from **Settings > Notification Channels**. For example, you might send only failures to Slack while sending everything to a webhook for logging.

## Notification Modes

Control how frequently each container triggers notifications. Set a global default from **Settings > Notification Behaviour**, or override per container.

| Mode | Behaviour |
|------|-----------|
| **Immediate + summary** | Deduplicated alert when update is first detected, plus a scheduled digest. Will not re-alert for the same update on subsequent scans. |
| **Every scan** | Alert on every scan cycle that detects the update, even if already notified. No digest included. |
| **Summary only** | No immediate alerts. Updates are included in the daily digest only. |
| **Silent** | No notifications of any kind for this container. |

### Deduplication (Immediate + Summary Mode)

In the default mode, Sentinel tracks which updates it has already notified about:

- First detection of a new version: immediate notification sent
- Subsequent scans finding the same version: no duplicate notification
- Version changes (newer version appears): new notification sent
- State changes (update started, completed, failed): always notified regardless

Clear all deduplication state via the API: `DELETE /api/notify-states`.

## Per-Container Overrides

Override the global notification mode for specific containers:

### Via Container Detail Page

1. Navigate to the [container detail](Container-Detail) page
2. Open the **Notification Preferences** section
3. Select the desired mode
4. Click **Save**

### Via Settings Page

1. Navigate to **Settings > Per-Container Overrides**
2. Click **Add Override**
3. Select the container and choose the notification mode
4. Click **Save**

Per-container overrides are persistent and survive container recreation.

### Via API

```bash
# Set per-container notification mode
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"mode": "digest_only"}' \
  https://sentinel.example.com/api/containers/nginx/notify-pref

# Get per-container notification mode
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/containers/nginx/notify-pref

# Get all per-container overrides
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/settings/container-notify-prefs
```

## Daily Digest

The digest is a consolidated summary of all update activity, sent at a configurable time and frequency.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| **Digest enabled** | `true` | Enable or disable the scheduled digest |
| **Digest time** | `09:00` | Time of day to send the digest (server local time) |
| **Digest interval** | `24h` | How often to send (e.g. `24h` for daily, `168h` for weekly) |

Configure from **Settings > Notification Behaviour** or via the API:

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"digest_enabled": true, "digest_time": "09:00", "digest_interval": "24h"}' \
  https://sentinel.example.com/api/settings/digest
```

### Digest Content

The digest includes:

- **Pending updates** -- containers with available updates awaiting approval
- **Completed updates** -- successful updates since the last digest
- **Failed updates** -- update failures requiring attention
- **Rollbacks** -- any rollbacks performed since the last digest

### Trigger Manually

Send an immediate digest without waiting for the scheduled time:

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/digest/trigger
```

## Testing Notifications

Each notification channel has a **Test** button that sends a sample notification:

1. Navigate to **Settings > Notification Channels**
2. Find the channel you want to test
3. Click **Test**
4. Check your notification destination for the test message

Test notifications are clearly marked and do not represent actual update events.

## Legacy Environment Variables

Gotify and webhook providers can be configured via environment variables for backwards compatibility:

```bash
-e SENTINEL_GOTIFY_URL=http://gotify.example.com \
-e SENTINEL_GOTIFY_TOKEN=your-app-token \
-e SENTINEL_WEBHOOK_URL=https://webhook.example.com/sentinel \
-e SENTINEL_WEBHOOK_HEADERS="Authorization:Bearer token123,X-Custom-Header:value"
```

Channels configured via the web UI take precedence over environment variables. The web UI is recommended for new setups as it supports all seven providers and per-event filtering.

## See Also

- [Configuration](Configuration) -- all environment variables
- [Container Detail](Container-Detail) -- per-container notification overrides
- [REST API](REST-API) -- notification API endpoints
- [Troubleshooting](Troubleshooting) -- notification debugging
