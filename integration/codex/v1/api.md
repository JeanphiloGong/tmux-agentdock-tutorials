# Codex V1 reference

For a separate user installation, configure the top-level Codex `notify` array before TOML tables. Replace the example path with the absolute checkout path. Inspect any existing hook first; replacing the array disconnects it. The lab does not edit it.

```toml
notify = ["python3", "/absolute/path/to/tmux-agentdock/codex_hook.py"]
```

Codex appends one JSON argument, for example:

```json
{"type":"agent-turn-complete","thread-id":"01a00000-0000-7000-8000-000000000001"}
```

`TMUX` selects the server. Database lookup uses `CODEX_SQLITE_HOME`, then `CODEX_HOME`, then `~/.codex`. Configure the same roots in the agent and tmux server environments. The example accepts a 36-character hex-and-hyphen candidate only after lookup; the character check is not proof of existence.

| Function in `codex_hook.py` | Output or effect |
| --- | --- |
| `eligible(ref)` | `(cwd, parent_or_none)` for a persisted eligible row, otherwise `None` or a read/parse error |
| `resolve(pane)` | A [host row](../../host/v1/api.md) for an eligible current job; no assignment from a fork argument |
| `route(ref, tty)` | `(pane, job)` only for a unique route; `tty` is an absolute terminal path or `None` |
| `notify(event)` | Publishes one eligible completion and returns true; unsupported or unmatched events return false |

The standalone hook ignores malformed or unavailable evidence without interrupting Codex. Its zero exit status is not a delivery receipt. For diagnosis inspect the pane's `@agentdock` option locally. The example does not persist the assistant's response text or support arbitrary process wrappers.
