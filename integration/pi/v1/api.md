# Pi V1 reference

For an interactive installation outside the fixture lab, load the extension with `pi -e /absolute/path/to/tmux-agentdock/pi.ts`. Do not also load a second copy automatically. The adapter requires Pi 1.10.0's [session manager and lifecycle events](https://github.com/earendil-works/pi/blob/8d3d0b452c1f4fabe4bdd277df1a5dc616523fc2/packages/coding-agent/docs/extensions.md), `TMUX`, `TMUX_PANE`, an interactive context, and `python3` on the agent's PATH.

The extension invokes `python3 pi_bridge.py ACTION PANE PID GENERATION SID REF` with separate arguments. `PID` is the running Pi process; `GENERATION` is unique to one start; `SID` is the session header ID. `REF` is the absolute JSONL path or the empty string. It is never a shell fragment.

| Action | Preconditions and result |
| --- | --- |
| `start` | Matching foreground process group. Replace the [host row](../../host/v1/api.md) with `agent=pi`, `gen`, `sid`, `ref`, and current `job`. |
| `settled` | Same generation, session and foreground job. Refresh the reference. Signal activity only with a matching persisted header. Aborted runs do not send this action. |
| `stop` | Same generation, session and job. Remove that pane's association only. |

The bridge returns zero for an accepted transition. A failed ownership check, missing process or read error is nonzero. The extension suppresses subprocess errors and does not retry. A later valid registration repairs a missing association. `valid(row)` checks the first record's `type` and `id`; it is not a full transcript validator. Check persistence with Pi's `/session` before diagnosing fork failures.
