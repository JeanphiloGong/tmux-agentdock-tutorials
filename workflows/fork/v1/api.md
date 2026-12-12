# Fork V1 reference

Both entry points take an existing `%N` on the server selected by `TMUX`. They are registered by the [host](../../../integration/host/v1/api.md), not by provider hooks.

| Binding | CLI equivalent | Placement |
| --- | --- | --- |
| `prefix + f` | `python3 dock.py right %N` | `split-window -h` to the right |
| `prefix + F` | `python3 dock.py down %N` | `split-window -v` below |

`fork.run(action, pane)` returns and prints the new pane ID. `command(row, resume=False)` returns three separate arguments: the executable resolved on PATH, the provider verb and the validated reference. The normal verbs are `fork` and `--fork`; only the optional restore workflow requests `resume` and `--session`.

Inputs come from the [Codex resolver](../../../integration/codex/v1/api.md) or [Pi bridge](../../../integration/pi/v1/api.md). The source cwd is passed separately. The provider must be visible to the tmux server, not only to an interactive shell alias. No fallback to another agent, a directory search, or the parent ID occurs after failure.

A refusal, provider read failure or failed tmux command is nonzero. There is no retry. A launched process can still exit after a successful split. A fresh pane stays unbound until its provider reports a session. [Exercise both directions](implementation-spec.md) before using real credentials.
