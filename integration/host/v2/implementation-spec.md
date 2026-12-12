# Load the complete plugin without a Neovim checkout

By now the lab contains `agentdock.tmux`, `common.py`, `dock.py`, both providers, and the [fork](../../../workflows/fork/v1/implementation-spec.md), [activity](../../../workflows/activity/v1/implementation-spec.md) and [navigation](../../../workflows/navigation/v1/implementation-spec.md) modules. This chapter tests discovery and wiring. It does not publish a package or install into your real home.

## 1. Load from a different working directory

The original profiles call helper scripts in the Neovim tree. A standalone loader should still work when launched from another directory. Use the private server and temporary home from [Host V1](../v1/implementation-spec.md).

```bash
test "$HOME" = "$LAB/home"
tmux set -g @agentdock-keys fFJC
(cd "$HOME" && "$LAB/tmux-agentdock/agentdock.tmux")
tmux list-keys -T prefix C | grep 'dock.py menu'
tmux list-keys -T prefix F | grep 'dock.py down'
```

Expect `C` to open the menu and `F` to request a downward split. This exercises the WSL mapping on your current OS, not a WSL installation. The lab previously used `M`; changing the mapping does not restore a key you previously replaced. Remove that lab binding before the next test. Never remove someone else's binding on a shared server.

## 2. Let TPM discover the local directory

Use an existing trusted [TPM checkout](https://github.com/tmux-plugins/tpm/blob/e261deb1b47614eed3400089ce7197dc68acc4eb/scripts/source_plugins.sh). In the lab shell export `TPM_SOURCE` as its absolute directory. The test points TPM at a temporary plugin directory and uses its loader, not the network installer. It deliberately removes the earlier test bindings so success cannot come from a stale registration.

```bash
test "$HOME" = "$LAB/home"
test -f "$TPM_SOURCE/scripts/source_plugins.sh"
for k in f F J M C; do tmux unbind -T prefix "$k"; done
mkdir -p "$HOME/plugins"
ln -s "$LAB/tmux-agentdock" "$HOME/plugins/tmux-agentdock"
printf '%s\n' "set -g @plugin 'JeanphiloGong/tmux-agentdock'" > "$HOME/.tmux.conf"
tmux set-environment -g TMUX_PLUGIN_MANAGER_PATH "$HOME/plugins/"
tmux set -g @agentdock-keys fFJM
bash "$TPM_SOURCE/scripts/source_plugins.sh"
test "$(tmux list-keys -T prefix | grep -c 'dock.py')" = 4
tmux list-keys -T prefix M | grep 'dock.py menu'
python3 - <<'PY'
from navigation import live
assert {item['agent'] for item in live()} == {'pi','codex'}
print('both providers still live after reload')
PY
```

TPM runs executable `*.tmux` files and suppresses their output, so inspect `list-keys` instead of trusting the loader's exit code. Both providers should still be live. A checkout missing the executable bit will fail this test.

## 3. Translate the lab into an installation checklist

The following is a configuration example for a checkout **containing the tutorial implementation**. The pinned destination was empty. Do not expect TPM to download these files from the empty repository. Use exactly one loading strategy.

```tmux
# Local checkout: set the keys first, then load the executable.
set -g @agentdock-keys 'fFJM'
run-shell '/absolute/path/to/tmux-agentdock/agentdock.tmux'
```

After publication, the TPM alternative is to declare `set -g @plugin 'JeanphiloGong/tmux-agentdock'` before your existing TPM loader instead of `run-shell` above. Use `fFJC` for the original WSL menu key. Keep a copy of your old bindings; disable just the old `f`, `F`, `J` and menu helper lines so they do not override the plugin. Loading TPM alone cannot register the [Codex hook](../../codex/v1/api.md) or [Pi extension](../../pi/v1/api.md). Follow their manual setup instructions separately, using the same real checkout and absolute paths. Do not carry the lab's fake programs or temporary HOME into that environment.

For a release check on each platform, start a fresh tmux server, confirm the four bindings, open a real agent in each of two panes, and check `/session` or the recorded Codex thread. After an independently authorized normal turn, verify the menu, `J`, and `f`/`F` from the intended pane. Compare parent and child IDs and repeat after reload. Test one absent provider. Record Linux and WSL separately: local fixtures do not certify real model traffic, native Windows processes, the hosted install, or success on another OS.

To back out, remove the loader and the specific provider integrations you installed, restore your old key definitions and start a fresh server when convenient. Existing servers retain options and bindings. Continue to [optional recovery](../../../workflows/restore/v0/design-and-contracts.md) before cleaning the lab, or use the cleanup instructions in the [index](../../../README.md).
