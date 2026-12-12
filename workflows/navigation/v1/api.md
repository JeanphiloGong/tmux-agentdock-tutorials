# Navigation V1 reference

The [host](../../../integration/host/v1/api.md) expands the compatible tmux client PID when a user presses a key. All actions run on the same server. A detached script with no explicit client is not a substitute for the keypress.

| Action | Selection rule | Observable effect |
| --- | --- | --- |
| `prefix + J` / `jump` | First live item in recency order | Switch the requesting client to that pane |
| `prefix + M` or `C` / `menu` | Up to twelve live rows | Show `agent %pane` entries with keys `1` through `9`, then `a` through `c` |
| `pick` | Exact captured token, validated again | Switch only if the same association still owns the item |

`navigation.live()` yields matching [history items](../../activity/v1/api.md). `select()` returns a pane ID; `select(token)` rejects an expired token with `ValueError`. A client disconnect, empty history or stale choice is a refusal. Dismissing the menu makes no change. A jump never launches or resumes an agent.

The example supports ordinary absolute installation paths containing letters, digits, slash, dot, underscore, comma, plus and hyphen. This restriction concerns the callback script, not the session file. The menu does not display summaries or take command text from an agent. Concurrent changes after the final check cannot be prevented by a tmux client command. [Check a stale selection](implementation-spec.md).
