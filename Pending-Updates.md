# Pending Updates

The Pending Updates page (also called the update queue) lists all containers with available updates that are waiting for human approval. Only containers with a `manual` [update policy](Update-Policies) appear here.

![Pending Updates Queue](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/queue.png)

## How Updates Get Queued

During each scan cycle, Sentinel checks every non-pinned container against its registry. When a new image version is detected for a container with a `manual` policy:

1. The update is added to the approval queue
2. A notification is sent (if [configured](Notifications))
3. The update appears on the Pending Updates page
4. The "Updates Pending" stat card on the [dashboard](Dashboard) increments

Updates for `auto`-policy containers bypass the queue entirely and are applied immediately.

## Queue Actions

Each queued update has three action buttons:

### Approve

Click **Approve** to start the update immediately. Sentinel will execute the full [update lifecycle](Update-Policies#update-lifecycle):

1. Take a pre-update snapshot of the container configuration
2. Set the `sentinel.maintenance=true` label
3. Pull the new image
4. Stop and remove the old container
5. Recreate the container with the new image and identical configuration
6. Wait for the grace period
7. Run a health check (verify the container is still running)
8. On success: clear the maintenance label, log the update, send a notification
9. On failure: roll back to the snapshot, send a failure notification

### Reject

Click **Reject** to dismiss the update from the queue. The update will reappear on the next scan if the newer version is still available upstream. Use this when you want to delay the update but not permanently ignore it.

### Ignore

Click **Ignore** to permanently skip this specific version. The ignored version will not reappear in the queue, even on subsequent scans. If a newer version is released after the ignored one, that newer version will be queued normally.

To clear all ignore states, use the API or wait for the container to be manually updated to any version.

## Queue Information

Each entry in the queue shows:

| Column | Description |
|--------|-------------|
| **Container** | Container name and current image |
| **Current Version** | The resolved version currently running (e.g. `1.25.3`), plus the digest |
| **Available Version** | The new version detected upstream (e.g. `1.25.4`), plus the digest |
| **Detected At** | When the update was first detected |
| **Policy** | Current policy (always `manual` for queued items) |
| **Actions** | Approve, Reject, Ignore buttons |

## Bulk Queue Actions

You can act on multiple queued updates at once:

1. Select updates using the checkboxes
2. Use the bulk action buttons:
   - **Approve All** -- approve all selected updates
   - **Reject All** -- reject all selected updates

Approved updates are processed sequentially -- Sentinel updates one container at a time to avoid overwhelming the host.

## Rollback on Failure

If a container fails its health check after updating (i.e. it crashes or stops within the grace period), Sentinel automatically rolls back:

1. The failed container is stopped and removed
2. The pre-update snapshot is used to recreate the container with its previous image and configuration
3. A `rollback_succeeded` or `rollback_failed` notification is sent
4. The event is logged in the [activity log](History-and-Logs)

You can also manually trigger a rollback from the [container detail](Container-Detail) page at any time, using any available snapshot.

## Dashboard Banner

When updates are pending, a dismissible banner appears at the top of the dashboard showing the count of pending updates. Click the banner to navigate directly to the queue page. Dismiss the banner to hide it until the next scan detects new updates.

## See Also

- [Update Policies](Update-Policies) -- how auto, manual, and pinned policies work
- [History & Logs](History-and-Logs) -- view completed updates and their outcomes
- [Container Detail](Container-Detail) -- rollback, snapshots, and per-container actions
- [Notifications](Notifications) -- configure alerts for queued updates
