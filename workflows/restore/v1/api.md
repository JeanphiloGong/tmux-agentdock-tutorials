# Capture V1 reference

`python3 capture.py /absolute/private/layouts/last` reads the final layout on the selected server. `capture.capture(Path(...))` returns the number of eligible rows. Zero is a valid empty capture. Layout errors are nonzero; unavailable provider evidence omits that pane. A new attempt invalidates the old sidecar first.

For the proposed **dedicated server only**, the equivalent settings are below. Substitute trusted absolute paths without shell metacharacters. Create the private layout directory first. Do not replace existing hooks without reconciling their responsibilities. This configuration intentionally disables other programs' process replay.

```tmux
set -g @resurrect-dir '/absolute/private/layouts'
set -g @resurrect-processes 'false'
set -g @resurrect-hook-post-save-all 'python3 /absolute/plugin/capture.py /absolute/private/layouts/last'
```

The hook takes no automatically supplied layout argument. [Upstream save code](https://github.com/tmux-plugins/tmux-resurrect/blob/cff343cf9e81983d3da0c8562b01616f12e8d548/scripts/save.sh) selects `last` before invoking it. The adjacent `agentdock.json` is owned by this example, mode `0600` under a user-owned directory. Do not use a shared location.

| JSON field | Meaning |
| --- | --- |
| `version`, `digest` | Integer `1` and lowercase SHA-256 of the complete layout bytes |
| `rows[].slot` | Three strings: session name, window index, pane index |
| `rows[].cwd` | Saved directory matched to the live pane |
| `rows[].agent`, `ref`, `sid` | `codex` plus thread ID and null, or `pi` plus absolute path and session ID |

This is a single replaceable snapshot. It is not an export format or a migration of the old Codex recovery files. [Capture exercise](implementation-spec.md) and [restore consumer](../v2/api.md).
