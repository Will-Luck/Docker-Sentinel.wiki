# Known Limits

Behaviour that is known and either deliberate or not fixed yet. Each entry says what you see and what to do.

---

## Reject hides an update only until the next scan

**What you see:** after you **Reject** an update in the queue, the notification digest and the dashboard's digest banner can still list it. If the update is still available, the next scan puts it back in the queue.

**Why:** Reject removes the queue entry but keeps the record that you were already told about this image, so the next scan does not notify you about it again.

**What to do:** to stop seeing a version, use **Ignore**. It removes the update from the queue and from the digest.

---

## A remote container removed outside Sentinel stays on the dashboard for a few minutes

**What you see:** when a container on an agent host is removed outside Sentinel (`docker rm`, Compose, another tool), its row can stay on the hub's dashboard for up to 5 minutes. An open page shows the change only after a reload.

**Why:** an agent sends its full container list when it connects, when the hub scans, and otherwise every 5 minutes.

**What to do:** start a scan, then reload the page. A later release sends the change within seconds.

---

## A hub restart during an agent self-update loses that one notification

**What you see:** if the hub restarts while an agent is updating itself (the hub waits up to 10 minutes for the agent to come back), the "agent updated" or "agent update failed" notification is not sent.

**Why:** the hub keeps that wait in memory only. The agent still reports the result when it reconnects, so the history entry is correct.

**What to do:** after restarting the hub during an agent update, check the History page for the result.

---

## A refused remote update shows "update started" first

**What you see:** since v3.0.1, a remote update shows an "update started" message in every open browser. If the hub then refuses the update (the host is paused, or the image signature check fails), the failure message follows. A refused local update shows only the failure.

**What to do:** nothing; the failure message and the History entry are correct.
