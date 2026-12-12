# Return to the conversation that finished

A task finishes in `%8`. You move the pane to another window before pressing `prefix + J`. Its old session and window coordinates are obsolete, but `%8` may still identify the same live job. Conversely, reopening another conversation in `%8` keeps the address and invalidates the destination.

The [original jump helper](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-jump-last) switches via stored session and window labels. The [old menu](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-menu) combines history with an orchestration dashboard. This design keeps the two navigation actions and drops that dependency.

## Proposed selection contract

Use the [activity snapshot](../../activity/v1/api.md) to find candidates, never as authority to switch. An item is live only while its pane, job stamp, agent, generation and conversation digest still match. Missing panes and stale associations are skipped. A process surviving an unobserved conversation change is a known limit of provider evidence.

- Jump selects the newest live completion, even when the most recent stored row is stale.
- Menu shows only live entries. Bind each selection to the arrival token, not the row index. If its conversation finishes again while the menu is open, the old token expires. Do not silently jump to the replacement.
- Identify the invoking client by its numeric PID, re-resolve its tmux client name, and address that client explicitly. Reject a missing client. tmux windows and pane focus can still be shared by clients viewing the same session.

A selection never starts a process, even if recovery is installed. It can only switch to an existing target. The last ownership check and `switch-client` are separate tmux operations; concurrent closure can still cause a refusal. Labels use fixed provider names and numeric pane IDs, never interpreted model text.

For review, consider A finishing before B, B switching sessions in place, then A moving to another window. Jump should find A. Choosing a stale B token should do nothing. Confirm whether skipping stale rows is the desired policy before release. [V1](../v1/implementation-spec.md) makes both choices testable.
