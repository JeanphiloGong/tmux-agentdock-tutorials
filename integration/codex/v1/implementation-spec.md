# Resolve a Codex notification before writing pane state

Start in the [host lab](../../host/v1/implementation-spec.md). This chapter ports the [routing rules](../v0/design-and-contracts.md) into a small Python adapter. A foreground `codex resume` can identify a thread before the first event. A fork cannot: its argument identifies the parent. Notifications are the normal way to learn the child.

## 1. Join thread evidence to a foreground job

Checkpoint: `codex_hook.py`

```python
import json
import os
import re
import sqlite3
import subprocess
import sys
from contextlib import closing
from pathlib import Path
from common import current, field, locked, owner, publish, tm


def eligible(ref):
    if not isinstance(ref, str) or not re.fullmatch(r'[0-9a-fA-F-]{36}', ref):
        return None
    home = os.getenv('CODEX_SQLITE_HOME') or os.getenv('CODEX_HOME') or Path.home() / '.codex'
    url = (Path(home) / 'state_5.sqlite').resolve().as_uri() + '?mode=ro'
    with closing(sqlite3.connect(url, uri=True, timeout=0.2)) as db:
        row = db.execute('SELECT source, rollout_path, cwd FROM threads WHERE id=?', (ref,)).fetchone()
    if not row or not row[0] or not row[1] or not Path(row[1]).is_file():
        return None
    source = json.loads(row[0]) if row[0].lstrip().startswith('{') else row[0]
    if source == 'subagent' or isinstance(source, dict) and 'subagent' in source:
        return None
    with open(row[1], encoding='utf8') as stream:
        meta = json.loads(stream.readline()).get('payload', {})
    return row[2], meta.get('forked_from_id')


def job(pane):
    stamp = owner(pane)
    proc = Path('/proc') / stamp.split(':')[0]
    argv = os.fsdecode((proc / 'cmdline').read_bytes()).rstrip('\0').split('\0')
    if Path(argv[0]).name in ('node', 'python3', 'bash', 'sh'):
        argv = argv[1:]
    if not argv or Path(argv[0]).name not in ('codex', 'codex.exe'):
        return None
    return stamp, argv[1:], proc


def resolve(pane):
    found = job(pane)
    if not found:
        return None
    stamp, args, proc = found
    row = current(pane)
    if row:
        return row if row['agent'] == 'codex' and eligible(row['ref']) else None
    if args[:1] == ['fork']:
        return None
    ref = args[1] if len(args) > 1 and args[0] == 'resume' else ''
    if not ref:
        for pair in (proc / 'environ').read_bytes().split(b'\0'):
            if pair.startswith(b'CODEX_THREAD_ID='):
                ref = os.fsdecode(pair.split(b'=', 1)[1])
                break
    if eligible(ref):
        return {'agent': 'codex', 'ref': ref, 'job': stamp}
    return None


def route(ref, tty):
    evidence = eligible(ref)
    if not evidence:
        return None
    cwd, parent = evidence
    exact, parents = [], []
    for pane in set(tm('list-panes', '-a', '-F', '#{pane_id}').splitlines()):
        try:
            found = job(pane)
            if not found:
                continue
            stamp, args, _ = found
            candidate = (pane, stamp)
            if tty:
                if field(pane, 'pane_tty') == tty:
                    exact.append(candidate)
                continue
            row = resolve(pane)
            if row and row['ref'] == ref:
                exact.append(candidate)
            elif (not row and not current(pane) and parent and args[:2] == ['fork', parent]
                  and field(pane, 'pane_current_path') == cwd):
                parents.append(candidate)
        except (OSError, ValueError, subprocess.SubprocessError):
            continue
    choices = exact or parents
    return choices[0] if len(choices) == 1 else None


def notify(event):
    if event.get('type') != 'agent-turn-complete':
        return False
    ref = event.get('thread-id')
    terminal = subprocess.check_output(['ps', '-o', 'tty=', '-p', str(os.getpid())], text=True).strip()
    tty = '/dev/' + terminal if terminal not in ('', '?') else None
    with locked():
        target = route(ref, tty)
        if not target:
            return False
        pane, stamp = target
        publish(pane, {'agent': 'codex', 'ref': ref, 'job': stamp}, True)
        return True


if __name__ == '__main__':
    try:
        if os.getenv('TMUX') and len(sys.argv) == 2:
            data = json.loads(sys.argv[1])
            if isinstance(data, dict):
                notify(data)
    except (OSError, ValueError, KeyError, TypeError, AttributeError,
            sqlite3.Error, subprocess.SubprocessError):
        pass
```

The adapter supports a direct foreground CLI or one simple launcher. It deliberately refuses unknown wrappers. A daemon with no terminal cannot bootstrap an unrelated bare pane from its directory. This stricter example also requires `cwd` in the database and a readable first JSONL record. A missing database raises on direct lookup; the best-effort notification entry point contains that error.

## 2. Exercise competing candidates

In the private lab, create a tiny SQLite store and two inert executables. They only write an argument trace and sleep. Keep them for later chapters. Never create these fixtures in your normal home or plugin checkout.

```bash
test "$CODEX_HOME" = "$LAB/codex"
python3 - <<'PY'
import json, os, sqlite3, subprocess, time
from pathlib import Path
from codex_hook import eligible, route, resolve
from common import current, locked, publish, tm
lab = Path(os.environ['LAB'])
home = lab / 'codex'
home.mkdir(exist_ok=True)
for name in ('pi', 'codex'):
    fake = lab / 'bin' / name
    fake.write_text('''#!/usr/bin/python3
import json, os, sys, time
from pathlib import Path
p = Path(os.environ['LAB']) / ('args-' + os.environ['TMUX_PANE'])
p.write_text(json.dumps(sys.argv[1:]))
time.sleep(7200)
''')
    fake.chmod(0o700)
parent, child, internal = [str(i)*36 for i in (1, 2, 3)]
with sqlite3.connect(home / 'state_5.sqlite') as db:
    db.execute('CREATE TABLE threads(id TEXT PRIMARY KEY,source TEXT,rollout_path TEXT,cwd TEXT)')
    for ref in (parent, child, internal):
        f = home / ref
        f.write_text(json.dumps({'payload': {'forked_from_id': parent if ref == child else None}}))
        db.execute('INSERT INTO threads VALUES(?,?,?,?)',
                   (ref, 'subagent' if ref == internal else 'cli', str(f), os.getcwd()))
assert not eligible(internal)
panes = [tm('new-window','-dP','-F','#{pane_id}','-c',os.getcwd(),str(lab/'bin/codex'),'fork',parent) for _ in range(2)]
for p in panes:
    for _ in range(100):
        if (lab / ('args-'+p)).exists(): break
        time.sleep(.02)
    assert (lab / ('args-'+p)).exists() and resolve(p) is None
assert route(child, None) is None
tm('kill-pane', '-t', panes[1])
p, stamp = route(child, None)
assert p == panes[0]
with locked(): publish(p, {'agent':'codex','ref':child,'job':stamp})
assert route(child, None)[0] == p and current(p)['ref'] == child
(lab/'source').write_text(p)
print('ambiguous -> unique -> exact')
PY
```

Expect `ambiguous -> unique -> exact`. The check supplies the missing-terminal case directly and seeds one binding; it does not assert that a live Codex daemon emitted a notification. The [API page](api.md) shows the actual hook entry. Continue to [Pi](../../pi/v1/implementation-spec.md).
