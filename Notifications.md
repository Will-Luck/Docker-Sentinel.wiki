# Notifications

Docker-Sentinel supports seven notification providers and offers fine-grained control over when and how notifications are sent.

## Notification Providers

| Provider | Configuration | Use Case |
|----------|---------------|----------|
| **Gotify** | Server URL + token | Self-hosted push notifications |
| **Slack** | Webhook URL | Team collaboration channels |
| **Discord** | Webhook URL | Community servers and team chat |
| **Ntfy** | Topic URL | Simple HTTP push notifications |
| **Telegram** | Bot token + chat ID | Personal or group messages |
| **Pushover** | User key + API token | Mobile push notifications |
| **Generic Webhook** | URL + custom headers | Integration with any HTTP endpoint |

## Configuring Channels

### Via Web UI

1. Navigate to **Settings > Notification Channels**
2. Click **Add Channel**
3. Select provider type
4. Enter provider-specific configuration
5. Choose which events to receive (see Event Types below)
6. Click **Test** to verify configuration
7. Click **Save**

### Via Environment Variables (Legacy)

Gotify and webhook providers can be configured via environment variables:

```yaml
environment:
  - SENTINEL_GOTIFY_URL=https://gotify.example.com
  - SENTINEL_GOTIFY_TOKEN=Aqt1vWxyz
  - SENTINEL_WEBHOOK_URL=https://webhook.example.com/sentinel
  - SENTINEL_WEBHOOK_HEADERS=Authorization:Bearer token123
```

Channels configured via the web UI take precedence over environment variables.

## Event Types

Each notification channel can filter events independently:

| Event | When Triggered |
|-------|----------------|
| `update_available` | New image version detected |
| `update_started` | Update begins (container stop) |
| `update_succeeded` | Update completed successfully |
| `update_failed` | Update failed validation |
| `rollback_succeeded` | Rollback to previous snapshot completed |
| `rollback_failed` | Rollback failed |
| `container_state` | Container stopped or started unexpectedly |

Enable or disable each event type per channel from the **Settings > Notification Channels** page.

## Notification Modes

Sentinel supports four notification modes that control message frequency and aggregation:

| Mode | Behaviour | Best For |
|------|-----------|----------|
| **Immediate + Summary** (default) | Deduplicated immediate alerts + daily digest | Production environments |
| **Every Scan** | Alert on every scan cycle when updates are available | High-priority services |
| **Summary Only** | Daily digest only, no immediate alerts | Low-priority or noisy environments |
| **Silent** | No notifications | Monitoring-only mode |

### Deduplication

In **Immediate + Summary** mode, Sentinel prevents duplicate notifications:
- If an update is pending and no state change occurs, no additional notification is sent
- State changes (new update available, update started, update completed) always trigger notifications
- The daily digest includes all pending and completed updates regardless of immediate notifications

## Setting Notification Behaviour

### Global Default

Set the default behaviour for all containers from **Settings > Notification Behaviour**:

1. Select the desired mode from the dropdown
2. Changes apply to all containers unless overridden

### Per-Container Overrides

Override notification behaviour for specific containers:

#### Via Dashboard

1. Expand the container accordion panel
2. Navigate to the **Notifications** section
3. Select the desired mode
4. Click **Save**

#### Via Settings Page

1. Navigate to **Settings > Per-Container Overrides**
2. Click **Add Override**
3. Select the container
4. Choose the notification mode
5. Click **Save**

Per-container overrides are persistent and survive container recreation.

## Daily Digest

### Configuration

The daily digest sends a consolidated summary of all update activity:

- **Default time**: 09:00 (server local time)
- **Frequency**: Daily (configurable to weekly or monthly)
- **Content**: Pending updates, completed updates, failed updates, rollbacks

Configure from **Settings > Notification Behaviour**:

```yaml
Daily Digest Time: 09:00
Frequency: Daily
Include Pending: Yes
Include Completed: Yes
Include Failed: Yes
```

### Digest Content

The digest includes:
- **Pending Updates** — containers with available updates awaiting approval
- **Completed Updates** — successful updates since last digest
- **Failed Updates** — update failures requiring attention
- **Rollbacks** — any rollbacks performed since last digest

## Dashboard Banner

When updates are pending, a dismissible banner appears at the top of the dashboard:

- Shows count of pending updates
- Click to navigate to update queue
- Dismiss button hides banner until next scan

Banner behaviour is configurable from **Settings > Notification Behaviour**.

## Testing Notifications

Each notification channel has a **Test** button that sends a sample notification to verify configuration:

1. Navigate to **Settings > Notification Channels**
2. Find the channel to test
3. Click **Test**
4. Check your notification destination for the test message

Test notifications are clearly marked and do not represent actual update events.

## Multi-Provider Setup

Sentinel supports multiple channels of the same type:

- **Example**: Send critical events to Gotify, summaries to Slack, and container state changes to a webhook
- Configure separate channels with different event filters
- Each channel operates independently

## Troubleshooting

### Not Receiving Notifications

1. Check channel configuration from **Settings > Notification Channels**
2. Verify event types are enabled for the channel
3. Use the **Test** button to verify provider reachability
4. Check Sentinel logs for error messages
5. Ensure notification mode is not set to **Silent**

### Duplicate Notifications

- Verify only one channel is configured per provider
- Check for both environment variable and web UI configurations (web UI takes precedence)
- Ensure **Every Scan** mode is not enabled unless required

### Missing Digest

- Verify digest is enabled from **Settings > Notification Behaviour**
- Check configured digest time matches expected delivery time
- Ensure at least one channel is configured to receive digest events
