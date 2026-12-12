# Jump to the last live conversation

The [activity exercise](../../activity/v1/implementation-spec.md) left Pi first and Codex second. If Pi exits, `J` should return to Codex. If someone chooses an expired menu entry, switching to Codex instead would be surprising. The [design](../v0/design-and-contracts.md) therefore uses different rules for a jump and a specific selection.

## 1. Resolve the destination at selection time

Checkpoint: `navigation.py`

```python
import re
import shlex
import subprocess
from pathlib import Path
from activity import identity, recent
from common import current, locked, tm


def live():
    for item in recent():
        p = item['pane']
        try:
            row = current(p)
            if (row and row['agent'] in ('pi', 'codex') and row['agent'] == item['agent']
                    and row['job'] == item['job'] and row.get('gen') == item['gen']
                    and identity(row) == item['key'] and re.fullmatch(r'[a-f0-9]{24}', item['token'])):
                yield item
        except (ValueError, OSError, KeyError, subprocess.SubprocessError):
            continue


def select(token=None):
    for item in live():
        if token is None or item['token'] == token:
            return item['pane']
    raise ValueError('entry unavailable')


def client_name(pid):
    if not re.fullmatch(r'[1-9][0-9]*', pid):
        raise ValueError('no requesting client')
    clients = tm('list-clients', '-F', '#{client_pid} #{client_name}')
    for line in clients.splitlines():
        number, _, name = line.partition(' ')
        if number == pid and name:
            return name
    raise ValueError('client disconnected')


def run(action, pane, client, token):
    name = client_name(client)
    if action in ('jump', 'pick'):
        with locked():
            target = select(token if action == 'pick' else None)
            tm('switch-client', '-c', name, '-t', target)
        return
    if action != 'menu' or not re.fullmatch(r'%[0-9]+', pane):
        raise ValueError('invalid menu request')
    entries = list(live())
    if not entries:
        raise ValueError('no live conversations')
    script = str(Path(__file__).with_name('dock.py').resolve())
    if not re.fullmatch(r'[/A-Za-z0-9._,+-]+', script):
        raise ValueError('unsupported menu installation path')
    args = ['tmux','display-menu','-c',name,'-t',pane,'-T','AgentDock']
    for key, item in zip('123456789abc', entries):
        label = item['agent'] + ' ' + item['pane']
        call = shlex.join(['python3', script, 'pick', pane, client, item['token']])
        args.extend([label, key, 'run-shell -b "' + call + '"'])
    subprocess.run(args, check=True)
```

`client_name` resolves the PID captured by the binding rather than whichever client happened to be most recently active. `switch-client` accepts a pane target and selects its associated window and session. The menu is interactive: never hold the writer lock or apply the host's short subprocess timeout while waiting for a user. Only fixed labels, validated pane IDs and opaque tokens appear in its commands. The path restriction avoids interpreting punctuation through another tmux command parser.

## 2. Replace the owner under an open selection

This check mutates the private server's Pi association, not a real Pi session. The old token still exists in history but should no longer resolve. Restore the original row at the end so the next chapter can use both panes.

```bash
python3 - <<'PY'
from activity import recent
from common import current, locked, publish
from navigation import select
first, second = recent()
p = first['pane']
assert select() == p and select(first['token']) == p
with locked():
    original = current(p)
    try:
        publish(p,dict(original,gen='replacement'))
        assert select() == second['pane']
        try: select(first['token'])
        except ValueError: print('stale selection refused')
        else: raise AssertionError('selected a replacement')
    finally: publish(p,original)
PY
```

Expect `stale selection refused`. This proves selection logic, not interactive display. To try it manually, attach from a second terminal using the private socket path shown by `printf '%s\n' "$LAB/sock"`. Use `tmux -S /actual/lab/sock attach -t lab` outside any other tmux server. On a fresh server the prefix is `Ctrl-b`. Press `prefix + M`, choose `2` for Codex, then `prefix + J` for Pi. Detach with `prefix + d`. The [API page](api.md) lists restrictions. Continue to [standalone installation](../../../integration/host/v2/implementation-spec.md).
