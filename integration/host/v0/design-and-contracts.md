# Which pane owns a keypress?

Press `prefix + f` in a Codex pane, then move to a Pi pane while the background job starts. Both shells are in the same checkout. The new conversation must branch from the first pane or the operation must stop. A pathname, the current focus and a conversation identifier answer three different questions.

This is a design for the [host](../.plan.md). The [source revisions](../../../.plan.md) predate the standalone plugin. The policies marked **proposed** throughout this series form one worked example, not approved plugin defaults.

## Read the old dispatch path

The [Linux profile](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/.tmux.conf) and [WSL profile](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/.tmux.conf.wsl) run TPM and then bind these keys directly to files under the Neovim checkout:

| Prefix key | Action | What must survive extraction |
| --- | --- | --- |
| `f`, `F` | `codex-tmux-fork-current h` or `v` | Right or below, from the original pane |
| `J` | `codex-tmux-jump-last` | Return to a live conversation |
| Linux `M`, WSL `C` | `codex-tmux-menu` | Choose a recent conversation |

The [fork helper](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-fork-current) reads `TMUX_PANE` or asks tmux for a pane when it runs. That is too late to establish which pane initiated an asynchronous action. The binding should capture `#{pane_id}` and `#{client_pid}` when tmux expands the command. A later lookup may validate the captured target but cannot silently replace it.

## Split the responsibilities

The host owns loading, the prefix table and dispatch on the original tmux server. An adapter owns the evidence linking a conversation to a running foreground job. A workflow requests a split, records a completion, or selects a destination. Loading the host does not write user configuration, launch an agent or assume a status-bar layout.

| Input or state | Writer | What a reader may infer |
| --- | --- | --- |
| Server socket, client PID, `%` pane ID | tmux | Address inside this running server, not a durable identity |
| Foreground process group and leader start time | Operating system | A different job invalidates a cached association even if the pane survived |
| Agent, reference, job stamp | Validated adapter | Last observed association for that job, not proof of an unreported in-process switch |
| Action and direction | Binding | Fixed operation, never user text evaluated as a shell command |

For a fork, the host addresses the original pane, checks the current job and asks the matching adapter. No provider, invalid identity or conflicting evidence means no split. A dispatch failure does not retry against the other agent. A delayed completion takes the opposite route: the adapter identifies the pane before publishing a change; it cannot borrow the user's current focus. Jump and menu selection must also know which client requested the change.

## Proposed lab boundaries

Use Linux or WSL with Linux `/proc`, procps, Python 3.10+ and tmux 3.5a as the reference environment. This is a test target, not a minimum-version guarantee. Use an explicit four-key mapping to opt into replacing existing bindings, including tmux's built-in `f`. Without opt-in, leave bindings alone. Reloading the same mapping is idempotent; changing or removing it requires removing the old keys or starting a fresh server. Never silently erase someone else's bindings.

Install the Codex hook and Pi extension manually. An unavailable provider must not prevent the other from loading. These choices avoid an installer that edits multiple applications' configuration. Minimum support, key takeover and setup automation still need maintainer approval.

## Review by example

1. Pane `%3` starts a right split, focus moves to `%4`. Only `%3` may supply the directory and agent reference. Closing `%3` before validation must stop the request.
2. A shell replaces Pi in `%3`. The old job stamp no longer matches. A new shell in the same directory is not a provider.
3. Two clients view the same server. A jump requested by one must not switch the other. Missing client identity is a refusal, not permission to guess.

The [next chapter](../v1/implementation-spec.md) establishes the dispatcher. The [Codex](../../codex/v0/design-and-contracts.md) and [Pi](../../pi/v0/design-and-contracts.md) designs own the identity evidence. [Host V2](../v2/implementation-spec.md) brings the parts together. These examples specify expected behavior, not runtime results.
