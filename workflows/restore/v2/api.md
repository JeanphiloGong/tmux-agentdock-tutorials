# Resume V2 reference

This optional consumer reads the [V1 sidecar](../v1/api.md). The example is for a dedicated tmux server with a trusted private layout directory. Configure the V1 settings first, then add this hook, substituting the same absolute paths:

```tmux
set -g @resurrect-hook-post-restore-all 'python3 /absolute/plugin/resume.py /absolute/private/layouts/last'
```

`python3 resume.py /absolute/private/layouts/last` prints a JSON array of dispatched child pane IDs. An empty array means no new launches. It does not prove every requested conversation is running. `restore(Path(...))` returns the same list in Python.

| Condition | Effect |
| --- | --- |
| Process replay not disabled, invalid sidecar permissions, missing snapshot, unknown version, or wrong layout digest | Stop before requesting any split; CLI fails |
| Missing or busy destination, stale identity, unavailable provider, or invalid provider reference | Skip that candidate; other eligible rows may continue |
| Eligible Codex row | Run `codex resume THREAD` in a sibling of the restored shell |
| Eligible Pi row | Run `pi --session FILE` after matching the file's session header |
| Previously dispatched layout and anchor | Skip while the server retains its `@agentdock-resumed-<digest>-<anchor-number>` option |

The operation is not transactional across rows. A program can exit after a split; a crash or marker failure can leave a child without a recorded dispatch. Check running panes before retrying. The example does not deduplicate across independent anchors or servers. A digest checks layout bytes only. Never import an untrusted sidecar or point this at a shared directory.

A successful resume uses the normal [Codex](../../../integration/codex/v1/api.md) or [Pi](../../../integration/pi/v1/api.md) identity flow. To disable recovery, remove both example hooks and restore your previous `@resurrect-processes` policy. The sidecar is not erased automatically. [Replay the restart scenario](implementation-spec.md).
