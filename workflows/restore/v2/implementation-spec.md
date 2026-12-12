# Resume in a new server and wait for fresh ownership

Start with the private layout from [capture](../v1/implementation-spec.md). Restoring is not forking. The original session should reopen, but the new server must not inherit the old server's `%N` identifiers, foreground process IDs, or menu tokens. Use this optional example only with the [dedicated profile](../v1/api.md).

## 1. Preflight the layout and each destination

The snapshot maps logical slots to references. Take one snapshot of current positions before launching anything. Validate the saved layout and directory, then use the same provider checks as [fork](../../fork/v1/api.md) with `resume=True`. A matching launched marker prevents a repeated invocation from creating another pane. It is a record of dispatch, not a success receipt.

Checkpoint: `resume.py`

```python
import json
import os
import sqlite3
import subprocess
import sys
from pathlib import Path
from capture import layout, positions, sidecar
from common import current, field, locked, owner, tm
from fork import command


def restore(last):
    if tm('show', '-gqv', '@resurrect-processes') != 'false':
        raise ValueError('dedicated recovery profile required')
    with locked():
        file = sidecar(last)
        info = file.stat()
        if file.is_symlink() or info.st_uid != os.getuid() or info.st_mode & 0o077:
            raise ValueError('untrusted sidecar')
        state = json.loads(file.read_text())
        digest, saved = layout(last)
        if state['version'] != 1 or state['digest'] != digest:
            raise ValueError('wrong layout')
        live = positions()
        launched = []
        for row in state['rows']:
            slot = tuple(row['slot'])
            pane = live.get(slot)
            cwd = saved.get(slot)
            if not pane or not cwd or cwd != row['cwd']:
                continue
            marker = '@agentdock-resumed-' + digest + '-' + pane[1:]
            try:
                if tm('show','-gqv',marker) or current(pane):
                    continue
                if field(pane,'pane_current_command') not in ('bash','sh','zsh','fish'):
                    continue
                if field(pane,'pane_current_path') != cwd:
                    continue
                stamp = owner(pane)
                if stamp.split(':')[0] != field(pane,'pane_pid'):
                    continue
                argv = command(row, resume=True)
                if owner(pane) != stamp:
                    continue
                child = tm('split-window','-d','-h','-t',pane,'-c',cwd.replace('#','##'),
                           '-P','-F','#{pane_id}',*argv)
                tm('set','-g',marker,child)
                launched.append(child)
            except (OSError, KeyError, ValueError, sqlite3.Error, subprocess.SubprocessError):
                continue
        return launched


if __name__ == '__main__':
    print(json.dumps(restore(Path(sys.argv[1]))))
```

The shell check is a conservative job check, not proof that its input line is empty. This is why the command creates a sibling with an argument vector instead of typing into a terminal. The original shell remains intact. The marker belongs to this running server and anchor. Moving or replacing the anchor is not a supported retry strategy. If a marker write fails after a split, inspect the server before retrying.

## 2. Recreate positions with new pane IDs

Run from the lab's plugin directory, with the original socket still running. This exercise starts a second isolated tmux server and constructs only the shell positions a layout restore would normally create. A scratch window ensures different runtime IDs. It checks a mismatched layout, a missing Codex rollout, Pi resume, subsequent Codex resume, and repeated execution. The inert programs are still the only executables on these paths.

```bash
test "$(command -v pi)" = "$LAB/bin/pi"
test "$(command -v codex)" = "$LAB/bin/codex"
python3 - <<'PY'
import json, os, subprocess, time
from pathlib import Path
from common import current, tm
from capture import positions, sidecar
from resume import restore
lab = Path(os.environ['LAB'])
last = lab / 'layouts' / 'last'
rows = json.loads(sidecar(last).read_text())['rows']
old = positions()
socket = str(lab / 'restart')
env = dict(os.environ)
env.pop('TMUX',None)
subprocess.run(['tmux','-S',socket,'-f','/dev/null','new-session','-d','-s','lab',
                '-x','160','-y','48','sleep','7200'],env=env,check=True)
os.environ['TMUX'] = socket + ',0,0'
tm('set','-g','@resurrect-processes','false')
for index in (7,8,9):
    tm('new-window','-d','-t',f'lab:{index}','sleep','7200')
for r in rows:
    session, window, index = r['slot']
    assert session == 'lab' and index == '0'
    tm('new-window','-d','-c',r['cwd'],'-t',f'lab:{window}','bash','--noprofile','--norc')
now = positions()
assert all(now[tuple(r['slot'])] != old[tuple(r['slot'])] for r in rows)
original = last.read_bytes()
try:
    last.write_bytes(original + b'changed\n')
    try: restore(last)
    except ValueError: pass
    else: raise AssertionError('digest mismatch accepted')
finally: last.write_bytes(original)
refs = {r['agent']:r['ref'] for r in rows}
rollout = lab / 'codex' / refs['codex']
missing = rollout.with_suffix('.missing')
rollout.rename(missing)
try: pi_children = restore(last)
finally: missing.rename(rollout)
codex_children = restore(last)
assert len(pi_children) == len(codex_children) == 1 and restore(last) == []
for child,verb,agent in [(pi_children[0],'--session','pi'),(codex_children[0],'resume','codex')]:
    trace = lab / ('args-'+child)
    for _ in range(100):
        if trace.exists() and trace.stat().st_size: break
        time.sleep(.02)
    assert json.loads(trace.read_text()) == [verb,refs[agent]]
    assert current(child) is None
print('two resumes; no duplicate or inherited bindings')
PY
```

Expect the printed result. A fixture child has no integration, so its association stays absent. A real Pi child registers on `session_start`. A real Codex child can be resolved from a validated `resume` argument for a fork; a later eligible notification establishes its normal association and activity. Neither dispatch synthesizes a completion or a `J` destination.

## 3. Check the handoff

For an independently authorized integration test, save a disposable dedicated server with both real providers, restore it with the [two hooks](api.md), and compare Pi `/session` and the actual Codex thread against the original identities. Check the new pane IDs, then the first real completion and jump. An existing running agent in the restored slot must be left alone. Repeat on Linux and WSL before claiming compatibility. The synthetic check does not run the upstream restore command or a live agent. Finish with [lab cleanup](../../../README.md#clean-up-the-lab).
