# History & Logs

Docker-Sentinel maintains a complete record of all update activity and dashboard actions. These are accessible from two separate pages in the web UI.

## Update History

The History page shows a chronological record of all container updates -- successful, failed, and rolled back.

![Update History](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/history.png)

### What's Recorded

Each history entry includes:

| Field | Description |
|-------|-------------|
| **Timestamp** | When the update occurred |
| **Container** | Name of the updated container |
| **Outcome** | Success, failure, or rollback |
| **Old Version** | The image/version before the update |
| **New Version** | The image/version after the update |
| **Duration** | How long the update process took |
| **Details** | Expandable panel with error logs (for failures) |

### Outcome Types

| Outcome | Meaning |
|---------|---------|
| **Update succeeded** | Container was updated and passed health checks |
| **Update failed** | Container update failed (image pull error, creation error, etc.) |
| **Rollback succeeded** | Container was rolled back to its snapshot after a failed update |
| **Rollback failed** | Rollback itself failed (requires manual intervention) |

### Filtering History

Filter the history view by:

- **Date range** -- show updates within a specific time period
- **Container** -- show history for a single container
- **Outcome** -- filter by success, failure, or rollback

## Activity Log

The Logs page is an audit trail of all actions performed within Sentinel, not just updates.

![Activity Log](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/logs.png)

### What's Logged

The activity log records:

- **Policy changes** -- when a container's update policy is changed, and to what
- **Update approvals** -- when a queued update is approved and by whom
- **Update rejections** -- when a queued update is rejected and by whom
- **Ignores** -- when a specific version is ignored
- **Settings changes** -- when poll interval, default policy, or other settings are modified
- **Scan events** -- when scans start and complete, how many containers were checked
- **Container actions** -- starts, stops, restarts, rollbacks triggered from the dashboard
- **Authentication events** -- logins, logouts, failed login attempts (when auth is enabled)
- **User management** -- user creation, deletion, role changes

### User Tracking

When [authentication](Authentication) is enabled, every action records which user performed it:

| User | Meaning |
|------|---------|
| `admin` (or username) | Action performed by an authenticated user |
| `system` | Action performed automatically by Sentinel (scans, auto-updates, scheduled digests) |
| `anonymous` | Action performed when authentication is disabled |

This makes the activity log a full audit trail for compliance and debugging purposes.

### Log Search

Use the search box at the top of the Logs page to filter entries by keyword. Search matches against the log message text, container names, and usernames.

## API Access

Both history and logs are accessible via the [REST API](REST-API):

```bash
# Get update history
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/history

# Get activity logs
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/logs
```

## Real-Time Updates

Both the History and Logs pages receive live updates via SSE (Server-Sent Events). New entries appear at the top of the list without requiring a page refresh.

## See Also

- [Pending Updates](Pending-Updates) -- updates awaiting approval
- [Dashboard](Dashboard) -- main overview of all containers
- [REST API](REST-API) -- programmatic access to history and logs
- [Notifications](Notifications) -- get alerted about update events
