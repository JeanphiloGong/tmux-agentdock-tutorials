# Record completions without storing answers

The [host publication path](../../../integration/host/v1/implementation-spec.md) looks for `activity.py` at completion time. Installing this file connects both adapters without a second notify hook. Follow the [proposed privacy rules](../v0/design-and-contracts.md): retain only the information needed for navigation and give each arrival a new selection token.

## 1. Keep one recent entry per conversation

Checkpoint: `activity.py`

```python
import hashlib
import json
import secrets
from common import tm


def identity(row):
    parts = [row['agent'], row['ref'], row.get('sid')]
    return hashlib.sha256(json.dumps(parts).encode()).hexdigest()


def recent():
    raw = tm('show', '-gqv', '@agentdock-recent')
    return json.loads(raw) if raw else []


def record(pane, row):
    key = identity(row)
    item = dict(key=key, token=secrets.token_hex(12), pane=pane,
                agent=row['agent'], job=row['job'], gen=row.get('gen'))
    tail = [old for old in recent() if old['key'] != key]
    tm('set', '-g', '@agentdock-recent', json.dumps([item] + tail[:11]))
    if tm('show', '-gqv', '@agentdock-notify') != 'off':
        tm('display-message', f"AgentDock: {row['agent']} settled in {pane}")
```

`record` runs under its caller's lock. Moving a conversation to the front is a single replacement of the server option. Readers see an old or a new list, never a partially written file. The generation is intentionally outside the conversation digest: reloading Pi replaces the old menu target on the next completion. `display-message` is a convenience on tmux's default client, not a broadcast guarantee.

## 2. Trigger the existing publishers

Use the two pane IDs from earlier chapters. Simulate three accepted arrivals, mute only the display, then submit the current Pi session through the bridge. A real notification is unnecessary.

```bash
python3 - <<'PY'
import os
from pathlib import Path
from common import current, locked, publish, tm
from activity import recent
from pi_bridge import main
lab = Path(os.environ['LAB'])
a, b = [(lab/name).read_text() for name in ('source','pi-pane')]
tm('set','-g','@agentdock-notify','off')
for pane in (a,b,a):
    with locked(): publish(pane,current(pane),True)
assert [x['pane'] for x in recent()] == [a,b]
old = recent()[1]['token']
r = current(b)
assert main('settled',b,r['job'].split(':')[0],r['gen'],r['sid'],r['ref'])
assert [x['pane'] for x in recent()] == [b,a] and recent()[0]['token'] != old
assert r['ref'] not in tm('show','-gv','@agentdock-recent')
print('two entries; Pi first; reference omitted')
PY
```

Expect the printed summary even with display disabled. Deliberately leave these entries in place for [navigation](../../navigation/v0/design-and-contracts.md). The check establishes the sequential replacement rule. It does not measure scheduling fairness or promise delivery to every attached client. See [activity settings](api.md).
