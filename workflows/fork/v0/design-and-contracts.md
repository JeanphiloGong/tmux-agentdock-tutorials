# Fork the selected conversation, not the directory

A user presses `prefix + F` in a Pi pane while Codex runs beside it. Both agents are in a checkout called `backend`. The end result is a new pane below Pi with independent history. Opening the newest session in `backend` might instead resume the parent or select a different user action entirely.

## Source to child

The [old helper](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-fork-current) separates direction from thread resolution and leaves the new pane unbound. Preserve that distinction. The [host](../../../integration/host/v0/design-and-contracts.md) identifies the source pane, not the child. Read the working directory from that exact pane and validate the agent reference before asking tmux to split.

| Validated source | New process arguments | When the child becomes known |
| --- | --- | --- |
| [Codex](../../../integration/codex/v0/design-and-contracts.md) | `codex fork THREAD` | A routed notification identifies the child, not the fork argument |
| [Pi](../../../integration/pi/v0/design-and-contracts.md) | `pi --fork FILE` | Its own extension starts and reports a new session |

The [Pi CLI](https://github.com/earendil-works/pi/blob/8d3d0b452c1f4fabe4bdd277df1a5dc616523fc2/packages/coding-agent/docs/cli.md) distinguishes `--session` from `--fork`. A fork creates a new session in the caller's directory. A file path is a single argument, including spaces. Do not send a constructed string to a shell prompt.

## Proposed failure policy

Reject an absent executable, unknown agent, missing rollout, or ephemeral Pi reference before splitting. Recheck the source immediately before calling tmux. Use `-h` for right and `-v` for below. No process can lock tmux focus and the provider's own state atomically; a last-moment change remains possible. If the split fails, report failure and do not retry. If the new process exits after creation, leave the result to tmux's `remain-on-exit` policy. Never automatically kill a pane that may already be in use.

A returned `%N` proves pane creation only. Forking the new child again before it has established its own identity must not repeat the original parent. [V1](../v1/implementation-spec.md) checks both argument vectors and this refusal. Whether to retain failed launches for inspection remains a product decision.
