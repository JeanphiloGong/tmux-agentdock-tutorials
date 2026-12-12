# Capture a pane before focus changes

The [host design](../v0/design-and-contracts.md) starts with an empty plugin checkout. This chapter adds a loader and a real dispatch boundary. A binding can now identify a live pane and reject a dead one. Fork and navigation commands will become available as their chapters add the corresponding files.

## Prepare a private lab

Use a new Bash shell outside tmux on Linux, with tmux 3.5a, procps, Python 3.10+ with SQLite and Node 22.18+ for the later Pi example. Run the following setup once. Keep this shell and the same working directory for the whole series. Use a trusted temporary path without spaces, commas or `#`. No real credentials, agent executables, personal dotfiles or existing tmux socket are needed.

```sh
export LAB=$(mktemp -d)
export HOME="$LAB/home" CODEX_HOME="$LAB/codex" PATH="$LAB/bin:/usr/bin:/bin"
unset TMUX TMUX_PANE CODEX_SQLITE_HOME BASH_ENV XDG_CONFIG_HOME
mkdir -p "$HOME" "$LAB/bin" "$LAB/tmux-agentdock"
cd "$LAB/tmux-agentdock"
export TMUX="$LAB/sock,0,0"
```

Each **Checkpoint** below is a complete new file relative to this directory. Execute the Bash checks after the files immediately above them, not all at the end. The snippets build a proposed implementation, not a description of a released plugin.

## 1. Ask the server about a specific pane

A pane survives a foreground process change. To detect that case, pair the foreground group ID with its leader's Linux start tick. `ps` may return many processes for the terminal; they must agree on one positive foreground group. A missing group leader is a refusal, not a reason to reuse old data.

Checkpoint: `common.py`

```python
import fcntl
import json
import os
import re
import subprocess
from contextlib import contextmanager
from pathlib import Path


def tm(*args):
    socket = os.environ.get('TMUX', '').rsplit(',', 2)[0]
    if not socket.startswith('/'):
        raise ValueError('no tmux socket')
    return subprocess.check_output(['tmux', '-S', socket, *args], text=True,
                                   timeout=4, stderr=subprocess.DEVNULL).removesuffix('\n')


def field(pane, name):
    if not re.fullmatch(r'%[0-9]+', pane):
        raise ValueError('invalid pane')
    return tm('display-message', '-p', '-t', pane, '#{' + name + '}')


def owner(pane):
    if field(pane, 'pane_id') != pane or field(pane, 'pane_dead') != '0':
        raise ValueError('pane unavailable')
    tty = field(pane, 'pane_tty').removeprefix('/dev/')
    groups = subprocess.check_output(['ps', '-t', tty, '-o', 'tpgid='],
                                     text=True, timeout=2).split()
    if len(set(groups)) != 1 or int(groups[0]) <= 0:
        raise ValueError('no unique foreground job')
    pid = int(groups[0])
    stat = Path(f'/proc/{pid}/stat').read_text().rsplit(')', 1)[1].split()
    return f'{pid}:{stat[19]}'


@contextmanager
def locked():
    directory = Path.home() / '.cache' / 'tmux-agentdock'
    directory.mkdir(parents=True, mode=0o700, exist_ok=True)
    with (directory / 'lock').open('a') as handle:
        fcntl.flock(handle, fcntl.LOCK_EX)
        yield


def current(pane):
    raw = tm('show-options', '-pqv', '-t', pane, '@agentdock')
    if not raw:
        return None
    row = json.loads(raw)
    return row if row['job'] == owner(pane) else None


def publish(pane, row, completed=False):
    if row['job'] != owner(pane):
        raise ValueError('foreground changed')
    tm('set-option', '-p', '-t', pane, '@agentdock', json.dumps(row))
    if completed and Path(__file__).with_name('activity.py').is_file():
        from activity import record
        record(pane, row)
```

The lock serializes cooperating writers under one OS account and home. It does not freeze tmux or stop another application changing the foreground job. Callers hold it around read/modify/write, never around the lifetime of an agent. `publish` stores one JSON value to avoid mixing the previous reference with a new job. Until the activity chapter there is no completion consumer.

Start a fresh server with a harmless foreground process. The test uses a private socket; never substitute a live server.

```bash
env -u TMUX tmux -S "$LAB/sock" -f /dev/null new-session -d -s lab -x 160 -y 48 'exec sleep 7200'
python3 - <<'PY'
from common import field, owner, tm
p = tm('display', '-p', '#{pane_id}')
assert field(p, 'pane_id') == p
print(p, owner(p))
PY
```

Expect `%0` and a `PID:startTick` pair. A missing or inaccessible `/proc` is a platform limitation, not an empty conversation.

## 2. Install explicit prefix bindings

TPM executes an executable `*.tmux` file. Resolve the script location from its own path, not the pane's current directory. The Python entry point uses the same directory for workflow discovery. It only accepts the two mappings used in the original profiles. This keeps the example small and makes key takeover an explicit choice.

Checkpoint: `agentdock.tmux`

```sh
#!/bin/sh
set -eu
root=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd -P)
exec python3 "$root/dock.py" install
```

Checkpoint: `dock.py`

```python
import os
import shlex
import subprocess
import sys
from pathlib import Path
from common import owner, tm

ROOT = Path(__file__).resolve().parent


def install():
    keys = tm('show', '-gqv', '@agentdock-keys')
    if not keys:
        return
    if keys not in ('fFJM', 'fFJC'):
        raise ValueError('choose fFJM or fFJC')
    script = shlex.quote(str(ROOT / 'dock.py')).replace('#', '##')
    for key, action in zip(keys, ('right', 'down', 'jump', 'menu')):
        cmd = 'python3 ' + script + ' ' + action + ' #{pane_id} #{client_pid}'
        tm('bind-key', '-T', 'prefix', key, 'run-shell', '-b', cmd)


def main(action, pane='', client='0', token=''):
    if action == 'install':
        return install()
    if action == 'inspect':
        print(pane, owner(pane))
        return
    if action in ('right', 'down') and (ROOT / 'fork.py').is_file():
        from fork import run
        return run(action, pane)
    if action in ('jump', 'menu', 'pick') and (ROOT / 'navigation.py').is_file():
        from navigation import run
        return run(action, pane, client, token)
    raise ValueError('workflow unavailable')


if __name__ == '__main__':
    try:
        main(*sys.argv[1:])
    except (ValueError, OSError, KeyError, subprocess.SubprocessError) as exc:
        print('AgentDock: request declined:', type(exc).__name__, file=sys.stderr)
        if os.getenv('TMUX'):
            try:
                tm('display-message', 'AgentDock: request declined')
            except (ValueError, OSError, subprocess.SubprocessError):
                pass
        sys.exit(1)
```

```bash
chmod +x agentdock.tmux
./agentdock.tmux
! tmux list-keys -T prefix f | grep -q 'dock.py'
tmux set -g @agentdock-keys fFJM
./agentdock.tmux
./agentdock.tmux
test "$(tmux list-keys -T prefix | grep -c 'dock.py')" = 4
python3 dock.py inspect %0
if python3 dock.py inspect %99999; then exit 1; fi
```

The valid call prints the same pane and job. The negative call prints a refusal. Inspect `tmux list-keys -T prefix f`: the command still contains `#{pane_id}` until the key is pressed. These checks do not prove that an agent accepted a fork. Continue with the [Codex adapter](../../codex/v0/design-and-contracts.md) and [Pi adapter](../../pi/v0/design-and-contracts.md).
