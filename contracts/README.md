# Shared contract owners

This index identifies who resolves a question during design. No contract has been approved yet. See the [roadmap](../.plan.md) for dependencies and pinned sources.

| Question | Owner | Consumers |
| --- | --- | --- |
| Which pane initiated an action, and who may update it? | [Host](../integration/host/v0/.plan.md) | Both adapters and all workflows |
| Which thread or session is current? | [Codex](../integration/codex/v0/.plan.md), [Pi](../integration/pi/v0/.plan.md) for their respective agents | Fork, activity, recovery |
| When is the new conversation independent? | [Fork](../workflows/fork/v0/.plan.md) | Both adapters and host verification |
| Which completions enter history? | [Activity](../workflows/activity/v0/.plan.md) | Jump and menu |
| Is the destination still the same conversation? | [Navigation](../workflows/navigation/v0/.plan.md) | User-facing jump actions |
| Which saved conversations can be resumed? | [Recovery](../workflows/restore/v0/.plan.md) | Optional tmux-resurrect integration |
