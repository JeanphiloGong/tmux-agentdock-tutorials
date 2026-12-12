# Split right or down without typing into a shell

After [Codex V1](../../../integration/codex/v1/implementation-spec.md) and [Pi V1](../../../integration/pi/v1/implementation-spec.md), the lab has two live owners and two inert executables. The [design](../v0/design-and-contracts.md) requires an independent child, not a second writer to the parent. We can now add the file the host dispatches for `right` and `down`.

## 1. Construct the argument list before splitting

Call `current` first so a known Pi session never falls through to Codex. Revalidate the file or thread, resolve an executable in the server's PATH, then ask tmux to run an argument vector directly. `-c` and `-t` both refer to the original pane. Escape `#` in the working directory because tmux expands formats there.

Checkpoint: `fork.py`

```python
import shutil
from common import current, field, locked, owner, tm
from codex_hook import eligible, resolve
from pi_bridge import valid


def command(row, resume=False):
    agent = row['agent']
    ref = row['ref']
    if agent == 'pi' and valid(row):
        verb = '--session' if resume else '--fork'
    elif agent == 'codex' and eligible(ref):
        verb = 'resume' if resume else 'fork'
    else:
        raise ValueError('unavailable session')
    executable = shutil.which(agent)
    if not executable:
        raise ValueError('missing executable')
    return [executable, verb, ref]


def run(action, pane):
    direction = {'right': '-h', 'down': '-v'}[action]
    with locked():
        row = current(pane) or resolve(pane)
        if not row:
            raise ValueError('no source')
        argv = command(row)
        cwd = field(pane, 'pane_current_path')
        if not cwd or owner(pane) != row['job']:
            raise ValueError('source changed')
        child = tm('split-window', direction, '-t', pane, '-c', cwd.replace('#', '##'),
                   '-P', '-F', '#{pane_id}', *argv)
        print(child)
        return child
```

`resume=True` selects a verb for the optional recovery consumer. The fork dispatcher never passes it. A successful split prints an address; it does not copy the source's `@agentdock` option. SQLite lookup errors and parse failures must not create a pane. They may surface as provider errors on the command line.

## 2. Verify direction, arguments and ownership

These checks launch only the inert programs created earlier. Confirm that their paths point inside the lab before running them. The second child receives a file with spaces as a single argument. A third attempt from an unidentified child must be rejected.

```bash
test "$(command -v pi)" = "$LAB/bin/pi"
test "$(command -v codex)" = "$LAB/bin/codex"
python3 - <<'PY'
import os, json, time
from pathlib import Path
from common import current, field, tm
from fork import run
lab = Path(os.environ['LAB'])
for action, saved, axis, verb in [('right','source','pane_left','fork'),
                                  ('down','pi-pane','pane_top','--fork')]:
    source = (lab / saved).read_text()
    child = run(action, source)
    trace = lab / ('args-' + child)
    for _ in range(100):
        if trace.exists() and trace.stat().st_size: break
        time.sleep(.02)
    assert json.loads(trace.read_text()) == [verb, current(source)['ref']]
    assert int(field(child,axis)) > int(field(source,axis))
    assert current(child) is None
    try: run('right',child)
    except ValueError: pass
    else: raise AssertionError('reused parent')
    tm('kill-pane','-t',child)
try: run('down','%0')
except ValueError: print('unbound source refused')
else: raise AssertionError('split an ordinary job')
PY
```

Expect two child IDs and `unbound source refused`. The fixtures verify tmux geometry and argv, not model context inheritance. For a later real-agent check compare the child's new session ID with its parent's before asking it to branch again. See the [fork API](api.md) and continue to [activity](../../activity/v0/design-and-contracts.md).
