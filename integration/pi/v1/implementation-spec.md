# Publish the current Pi session

Use the [host lab](../../host/v1/implementation-spec.md) after the [Codex fixture](../../codex/v1/implementation-spec.md). The agent itself does not need to be installed to exercise the callbacks. This chapter uses a disposable interactive-process substitute and Pi's documented [lifecycle](../v0/design-and-contracts.md). A callback is not allowed to clear a different generation.

## 1. Put the ownership check in the bridge

The process running the extension can be a child of the foreground group leader. Compare its process group, not just its PID. Keep `ref` empty when there is no file. A later fork must validate the first JSONL record against the session ID; a path that now points to somebody else's file is not enough.

Checkpoint: `pi_bridge.py`

```python
import json
import os
import sys
from pathlib import Path
from common import current, locked, owner, publish, tm


def valid(row):
    path = Path(row['ref'])
    if not path.is_absolute() or not path.is_file():
        return False
    with path.open(encoding='utf8') as stream:
        header = json.loads(stream.readline())
    return (isinstance(header, dict) and header.get('type') == 'session'
            and bool(row['sid']) and header.get('id') == row['sid'])


def main(action, pane, pid, generation, sid, ref):
    with locked():
        stamp = owner(pane)
        if os.getpgid(int(pid)) != int(stamp.split(':')[0]):
            return False
        row = {'agent': 'pi', 'job': stamp, 'gen': generation,
               'sid': sid, 'ref': ref}
        if action == 'start':
            publish(pane, row)
            return True
        old = current(pane)
        if not old or old.get('gen') != generation or old.get('sid') != sid:
            return False
        if action == 'stop':
            tm('set-option', '-pu', '-t', pane, '@agentdock')
        elif action == 'settled':
            publish(pane, row, completed=bool(ref) and valid(row))
        else:
            return False
        return True


if __name__ == '__main__':
    sys.exit(0 if main(*sys.argv[1:]) else 1)
```

The following check uses the lab's sleeping pane as the process group. It supplies synthetic Pi data directly to the bridge; it does not turn `sleep` into Pi. The empty reference represents an ephemeral session.

```bash
python3 - <<'PY'
from common import current, owner
from pi_bridge import main, valid
pid = owner('%0').split(':')[0]
for gen in ('old', 'new'):
    assert main('start', '%0', pid, gen, gen, '')
assert not main('stop', '%0', pid, 'old', 'old', '')
assert current('%0')['gen'] == 'new' and not valid(current('%0'))
assert main('stop', '%0', pid, 'new', 'new', '') and current('%0') is None
print('late stop ignored; active stop cleared')
PY
```

## 2. Register the extension callbacks

Load the extension from its real checkout path so `import.meta.url` locates the adjacent bridge. Pi supplies the `ExtensionAPI` types. Node's type stripping lets the fixture import the same code without installing a second agent runtime. Each event awaits a bounded subprocess; a failed notification does not abort a model run.

Checkpoint: `pi.ts`

```typescript
import type { ExtensionAPI, ExtensionContext } from '@earendil-works/pi-coding-agent';
import { randomUUID } from 'node:crypto';
import { execFile } from 'node:child_process';
import { fileURLToPath } from 'node:url';
import { promisify } from 'node:util';

const exec = promisify(execFile);
const bridge = fileURLToPath(new URL('./pi_bridge.py', import.meta.url));

export default function register(pi: ExtensionAPI) {
  let generation = '';
  let sid = '';
  async function send(action: string, ctx: ExtensionContext) {
    const pane = process.env.TMUX_PANE;
    if (!ctx.hasUI || !process.env.TMUX || !pane || !generation) return;
    const ref = action === 'stop' ? '' : ctx.sessionManager.getSessionFile() ?? '';
    try {
      await exec('python3', [bridge, action, pane, String(process.pid),
        generation, sid, ref], { timeout: 3500 });
    } catch {
      // Integration failures must not interrupt Pi.
    }
  }
  pi.on('session_start', async (_, ctx) => {
    generation = randomUUID();
    sid = ctx.sessionManager.getSessionId();
    await send('start', ctx);
  });
  pi.on('agent_settled', async (event, ctx) => {
    if (!event.aborted) await send('settled', ctx);
  });
  pi.on('session_shutdown', async (_, ctx) => {
    await send('stop', ctx);
    generation = '';
  });
}
```

This fixture starts a real Node process on a second tmux terminal and supplies a minimal event emitter. It deliberately uses a path containing spaces. Leave the process running for the fork and history chapters.

```bash
python3 - <<'PY'
import os, time, json
from pathlib import Path
from common import current, tm
from pi_bridge import valid
lab = Path(os.environ['LAB'])
ref = lab / 'session with spaces.jsonl'
ref.write_text(json.dumps({'type':'session','id':'test-pi'}) + '\n')
program = '''
import register from './pi.ts';
const events = {};
register({on: (name, fn) => { events[name] = fn; }});
const ctx = {hasUI:true, sessionManager:{getSessionId:()=> 'test-pi',
  getSessionFile:()=> process.env.LAB + '/session with spaces.jsonl'}};
await events.session_start({},ctx);
await events.agent_settled({aborted:true},ctx);
await events.agent_settled({aborted:false},ctx);
setInterval(()=>{},60000);
'''
p = tm('new-window','-dP','-F','#{pane_id}','-c',os.getcwd(),
       'node','--experimental-strip-types','--input-type=module','-e',program)
for _ in range(100):
    if current(p): break
    time.sleep(.04)
assert valid(current(p)) and current(p)['ref'] == str(ref)
(lab / 'pi-pane').write_text(p)
print('Pi binding', p)
PY
```

Expect `Pi binding %N` for the new pane. This checks registration and the bridge, not Pi's loader, its UI, or every settlement outcome. See the [adapter reference](api.md) and [fork design](../../../workflows/fork/v0/design-and-contracts.md).
