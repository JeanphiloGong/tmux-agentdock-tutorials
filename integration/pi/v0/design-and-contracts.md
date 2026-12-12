# Follow a Pi conversation through replacement

Open two Pi sessions in the same directory, then run `/new` in the first. The pane, working directory and process can all be unchanged. The active session has changed. This is why the [host job stamp](../../host/v0/design-and-contracts.md) needs a second, session-specific identity.

The authorities here are Pi 1.10.0's [extension events](https://github.com/earendil-works/pi/blob/8d3d0b452c1f4fabe4bdd277df1a5dc616523fc2/packages/coding-agent/docs/extensions.md), [event types](https://github.com/earendil-works/pi/blob/8d3d0b452c1f4fabe4bdd277df1a5dc616523fc2/packages/coding-agent/src/core/extensions/types.ts) and [CLI reference](https://github.com/earendil-works/pi/blob/8d3d0b452c1f4fabe4bdd277df1a5dc616523fc2/packages/coding-agent/docs/cli.md). `PI_SESSION_FILE` is provided to shell tools, not a general promise about tmux's environment. Get the path from the running extension.

## Events as state changes

| Pi event | Proposed adapter action | Reason |
| --- | --- | --- |
| `session_start` | Register a fresh generation with the current session file or an empty reference | Startup, reload, new, resume and fork can all replace state |
| `agent_end` | No completion | Automatic retries, compaction or queued follow-ups may still run |
| `agent_settled` | Refresh the file and report a non-aborted stop for this generation | The run has stopped automatically; this is not a success verdict |
| `session_shutdown` | Release only this generation | Late cleanup must not remove a replacement session |

The extension owns the generation. The bridge checks that the calling Pi process belongs to the foreground process group on the target pane. The job stamp and generation must both match for late events. A stale start is avoided by awaiting each lifecycle handler; no background delivery queue is introduced.

## An empty reference is meaningful

A session can have no file, or the reported file may not have been written yet. Keep the pane identified as Pi so it cannot fall through to an old Codex cache. A fork or restart requires a readable persisted session. The example suppresses history for an empty reference and never uses `pi -c` as a substitute: that would choose by directory.

In a replacement exercise, register generation A, replace it with B, then send shutdown for A. B must remain. On exit without shutdown, the next foreground job invalidates the row. Outside an interactive tmux pane the extension should do nothing. [V1](../v1/implementation-spec.md) builds the extension and bridge. Completion retention is a separate [activity decision](../../../workflows/activity/v0/design-and-contracts.md).
