# Associate live conversations with a saved layout

This optional exercise begins after [Host V2](../../../integration/host/v2/implementation-spec.md). The [design](../v0/design-and-contracts.md) uses the final layout, not the temporary filename passed to an earlier hook. The lab uses a synthetic layout instead of writing to a real resurrect directory. Only use private directories and trusted files.

## 1. Locate the saved positions

Read tmux-resurrect's eleven-field pane record, whose session, window and pane indices occupy fields 2, 3 and 6 in one-based numbering. Field 8 is a colon-prefixed directory. Do not parse or execute field 11. The example rejects ambiguous positions and unsupported records. It assumes ordinary UTF-8 paths without tabs or newlines and a dedicated server without grouped sessions.

Checkpoint: `capture.py`

```python
import hashlib
import json
import os
import sqlite3
import subprocess
import sys
import tempfile
from pathlib import Path
from common import current, field, locked, tm
from codex_hook import eligible
from pi_bridge import valid


def positions():
    result = {}
    fmt = '#{session_name}\t#{window_index}\t#{pane_index}\t#{pane_id}'
    for line in tm('list-panes','-a','-F',fmt).splitlines():
        cols = line.split('\t')
        if len(cols) == 4:
            key = tuple(cols[:3])
            result[key] = cols[3] if key not in result else None
    return result


def layout(last):
    raw = last.read_bytes()
    saved = {}
    for line in raw.decode().splitlines():
        col = line.split('\t')
        if len(col) != 11 or col[0] != 'pane' or not col[7].startswith(':'):
            continue
        slot = (col[1],col[2],col[5])
        saved[slot] = col[7][1:] if slot not in saved else None
    return hashlib.sha256(raw).hexdigest(), saved


def sidecar(last):
    return last.parent / 'agentdock.json'


def capture(last):
    with locked():
        out = sidecar(last)
        out.unlink(missing_ok=True)
        digest, saved = layout(last)
        live = positions()
        rows = []
        for slot, cwd in saved.items():
            p = live.get(slot)
            if not p or not cwd:
                continue
            try:
                row = current(p)
                if not row or field(p, 'pane_current_path') != cwd:
                    continue
                if row['agent'] == 'pi' and valid(row):
                    sid = row['sid']
                elif row['agent'] == 'codex' and eligible(row['ref']):
                    sid = None
                else:
                    continue
                rows.append(dict(slot=slot, cwd=cwd, agent=row['agent'],
                                 ref=row['ref'], sid=sid))
            except (OSError, sqlite3.Error, KeyError, ValueError, subprocess.SubprocessError):
                continue
        with tempfile.NamedTemporaryFile('w',dir=out.parent,delete=False) as f:
            tmp = Path(f.name)
            json.dump(dict(version=1, digest=digest, rows=rows), f)
        try:
            if layout(last)[0] != digest:
                raise ValueError('layout changed during capture')
            os.replace(tmp, out)
        finally:
            tmp.unlink(missing_ok=True)
        return len(rows)


if __name__ == '__main__':
    print(capture(Path(sys.argv[1])))
```

The previous sidecar is invalidated before collection. An interrupted capture can leave no usable recovery state; it must not leave a stale snapshot pretending to be the newest one. A temporary file is private by default and promotion uses a rename in the same directory. This provides atomic visibility of the completed document, not protection against power loss.

## 2. Create a layout-shaped input

Keep the two adapter fixtures from the core chapters alive. Include the original sleeping pane so a missing owner is tested too. The shell fixture in V2 will reuse the recorded window numbers, not these pane IDs.

```bash
python3 - <<'PY'
import json, os, stat
from pathlib import Path
from capture import capture, field, layout, positions, sidecar
root = Path(os.environ['LAB']) / 'layouts'
root.mkdir(mode=0o700)
last = root / 'last'
lines = []
for (session, window, index), pane in positions().items():
    cwd = field(pane, 'pane_current_path')
    lines.append('\t'.join(['pane',session,window,'0',':',index,'lab',':'+cwd,'0','shell',':']))
last.write_text('\n'.join(lines)+'\n')
assert capture(last) == 2
state = json.loads(sidecar(last).read_text())
assert state['digest'] == layout(last)[0]
assert stat.S_IMODE(sidecar(last).stat().st_mode) == 0o600
assert {x['agent'] for x in state['rows']} == {'pi','codex'}
assert all('job' not in x and 'pane' not in x for x in state['rows'])
print('two private position records')
PY
```

Expect `two private position records`. The fixture checks format and filtering, not the upstream save engine. See [hook configuration](api.md) before continuing with [resume](../v2/implementation-spec.md).
