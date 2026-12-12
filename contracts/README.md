# Shared contract owners

Each design below owns one decision. The API pages describe the worked example, not a published compatibility promise. See the [roadmap](../.plan.md) for pinned sources and pending approvals.

| Decision | Design owner | Worked interface |
| --- | --- | --- |
| Which pane and client initiated an action? | [Host](../integration/host/v0/design-and-contracts.md) | [Loading, dispatch and pane state](../integration/host/v1/api.md) |
| Which pane owns a Codex completion? | [Codex](../integration/codex/v0/design-and-contracts.md) | [Notification and thread lookup](../integration/codex/v1/api.md) |
| Which Pi session is current after a switch? | [Pi](../integration/pi/v0/design-and-contracts.md) | [Extension lifecycle](../integration/pi/v1/api.md) |
| When is a new conversation independent? | [Fork](../workflows/fork/v0/design-and-contracts.md) | [Direction and launch](../workflows/fork/v1/api.md) |
| Which completions enter history? | [Activity](../workflows/activity/v0/design-and-contracts.md) | [Notifications and retention](../workflows/activity/v1/api.md) |
| Is a destination still the same conversation? | [Navigation](../workflows/navigation/v0/design-and-contracts.md) | [Jump and menu selection](../workflows/navigation/v1/api.md) |
| Which saved conversations can be resumed? | [Optional recovery](../workflows/restore/v0/design-and-contracts.md) | [Capture](../workflows/restore/v1/api.md) and [resume](../workflows/restore/v2/api.md) |
