# Activity V1 reference

`common.publish(pane, row, completed=True)` is the entry point. Use it only after the adapter validates the association, inside `common.locked()`. `activity.record` does not acquire another lock. `recent()` returns a newest-first list; absence means an empty list.

| Global tmux option | Writer | Meaning |
| --- | --- | --- |
| `@agentdock-notify` | User | `off` suppresses the transient message only; absent or other values enable it |
| `@agentdock-recent` | Activity consumer | JSON array of at most 12 metadata records, local to this server |

Each record has a `key` (SHA-256 of a JSON array containing provider, reference and optional session ID), `token` (24 hex digits for this arrival), `pane`, `agent`, `job`, and nullable `gen`. Tokens identify rows, not permissions. Raw references remain in the pane option, not in this history. Only cooperating writers are supported.

To mute messages run `tmux set -g @agentdock-notify off`. To clear recent activity deliberately while publishers are idle, use `tmux set -gu @agentdock-recent`. This does not clear individual pane bindings. Invalid JSON blocks reads and replacement until corrected. A message failure after a write leaves the new list intact. No history file, transcript, popup or notification daemon is created. See [the publication exercise](implementation-spec.md).
