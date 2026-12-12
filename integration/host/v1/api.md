# Host V1 reference

This is the interface of the [worked example](implementation-spec.md). It is local to a trusted user and one tmux server, not a remote service.

| Entry | Input | Effect |
| --- | --- | --- |
| `agentdock.tmux` or `python3 dock.py install` | Global `@agentdock-keys` | Empty leaves bindings unchanged. `fFJM` or `fFJC` explicitly replaces four prefix bindings. Other values fail before binding. |
| `python3 dock.py inspect %N` | Existing, live pane | Prints pane ID and foreground job stamp. Does not identify a conversation. |
| `dock.py ACTION PANE CLIENT [TOKEN]` | `right`, `down`, `jump`, `menu`, or `pick`; numeric client PID for navigation | Dispatches only to an installed workflow. `pick` is a menu callback. |

Use the absolute socket from `TMUX`. A tmux session name is not a socket and a pane number must include `%`. The normal executable returns zero on dispatch, one on a handled refusal. It does not roll back bindings already installed if the server disappears during installation. Reload the same mapping after reconnecting.

## Shared Python boundary

`owner(pane)` returns the current `PID:startTick` string or raises. `current(pane)` reads the pane option `@agentdock` and returns `None` for an absent or obsolete job. A valid row has `agent` (`codex` or `pi`), `ref` (provider string), and `job` (owner stamp). Adapter-specific fields may strengthen validation. The provider must still validate the reference; a match is not authentication.

Inside `locked()`, `publish(pane, row, completed=False)` rechecks the job, writes the pane option, then optionally calls `activity.record`. A history error does not undo the ownership write. The empty lock file is not session storage. Other processes under this account can read tmux options; do not put credentials or messages in them. No automatic retry or process spawning occurs on lookup failure.
