# A Codex thread is not a pane

Imagine two windows running `codex fork` from the same parent. A notification arrives via a shared server with no controlling terminal. Its inherited `TMUX_PANE` points to the original window. Writing there would make the next fork start from the wrong conversation.

The [existing notification hook](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-notify) solves two separate problems. First it asks whether the event represents a real CLI conversation. Only then does it ask which pane owns it. The [routing tests](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/test/codex-tmux-notify-routing.py) are the reference for shared-server ambiguity.

## Evidence and ownership

| Evidence | Meaning | Insufficient on its own |
| --- | --- | --- |
| `thread-id` in a completion | Candidate thread | Generic `id`, `CODEX_SESSION_ID` and tmux session names are not substitutes |
| `threads.source`, `rollout_path` | Persisted main thread with an existing rollout | An internal subagent can also have a real file |
| First rollout record's `payload.forked_from_id` | Lineage, not identity | Two children can share it |
| Foreground job, terminal, current association | Where the thread might be running | A cached pane ID can outlive the CLI |

The store is Codex's `state_5.sqlite`, opened read-only. An incompatible schema, unavailable file, absent row, or subagent marker cannot establish a publishable completion. Do not repair the store, infer identity from a filename, or redirect to Pi. A regular fork is not an internal agent merely because it has a parent.

## Proposed routing contract

For a usable terminal, require a live foreground Codex job on that terminal. Without a terminal, search all eligible jobs for an exact current thread first. Multiple matches mean stop. Only when there are zero exact matches may one matching `codex fork PARENT` in the recorded working directory establish a child. Require a unique candidate and do not overwrite a different known child by ancestry. A fresh daemon conversation without any trustworthy route remains unbound.

The [host](../../host/v0/design-and-contracts.md) owns the job stamp. The adapter validates and publishes the child reference under that stamp, then signals activity. It never records the parent's ID in the child pane. Between a same-process session switch and its first observed notification, a cache can be stale; process identity alone cannot close that gap.

## Worked outcomes

- One exact child in pane A and one possible parent match in pane B: choose A.
- Two sibling forks in the same directory, neither bound: do not guess. No ownership or activity change.
- A completed internal recap or an absent rollout: discard before routing.
- A validated `codex resume ID` without a completion: the fork action may use that ID, but this is not evidence that a task finished.

[V1](../v1/implementation-spec.md) exercises these distinctions against synthetic thread rows. Which future Codex schemas to support remains open; the example targets only the pinned schema.
