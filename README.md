# tmux-agentdock implementation specification

Build a tmux plugin that forks a Codex or Pi conversation, records when work settles, and takes you back to the right pane. The central problem is identity: two agents can share a directory, a pane can change conversations, and a restart can reuse a pane number.

This repository contains the complete English **tutorial draft** and implementation specification, not an installable distribution. The separate [plugin repository](https://github.com/JeanphiloGong/tmux-agentdock) now contains the first production slice (`864509f`): host loading, Codex/Pi ownership, fork, notifications, history, and navigation. The tutorials remain the source of the reviewed design path; their checkpoints use disposable fixtures and are intentionally more explicit than the compact production entrypoint. Product choices in the worked examples still require review before they become a compatibility promise. Do not copy the lab's fake programs or sample hook settings into a live setup.

## Read in order

Start with [the keypress scenario](integration/host/v0/design-and-contracts.md). For hands-on work, use one disposable lab for the whole series. The checks depend on the files and running fixture panes created earlier. Follow each row from left to right before moving on. V0, V1 and V2 are chapter milestones, not release numbers.

| Step | Design question | Implementation | Reference |
| --- | --- | --- | --- |
| 1 | [Which pane owns a keypress?](integration/host/v0/design-and-contracts.md) | [Create the lab and load the host](integration/host/v1/implementation-spec.md) | [Host](integration/host/v1/api.md) |
| 2 | [Which Codex thread finished?](integration/codex/v0/design-and-contracts.md) | [Route the notification and build fixtures](integration/codex/v1/implementation-spec.md) | [Codex](integration/codex/v1/api.md) |
| 3 | [What changes when Pi switches sessions?](integration/pi/v0/design-and-contracts.md) | [Connect the extension](integration/pi/v1/implementation-spec.md) | [Pi](integration/pi/v1/api.md) |
| 4 | [Fork or resume?](workflows/fork/v0/design-and-contracts.md) | [Split right or down](workflows/fork/v1/implementation-spec.md) | [Fork](workflows/fork/v1/api.md) |
| 5 | [What belongs in history?](workflows/activity/v0/design-and-contracts.md) | [Record completions](workflows/activity/v1/implementation-spec.md) | [Activity](workflows/activity/v1/api.md) |
| 6 | [Is the destination still live?](workflows/navigation/v0/design-and-contracts.md) | [Jump and open a menu](workflows/navigation/v1/implementation-spec.md) | [Navigation](workflows/navigation/v1/api.md) |
| 7 | Can the plugin load without personal dotfiles? | [Exercise the loader and TPM](integration/host/v2/implementation-spec.md) | [Host settings](integration/host/v1/api.md) |
| 8 (optional) | [What survives a restart?](workflows/restore/v0/design-and-contracts.md) | [Capture eligible sessions](workflows/restore/v1/implementation-spec.md) | [Capture](workflows/restore/v1/api.md) |
| 9 (optional) | How do we avoid duplicate launches? | [Resume on a second server](workflows/restore/v2/implementation-spec.md) | [Resume](workflows/restore/v2/api.md) |

The lab uses Linux `/proc`, tmux, Bash, Python with SQLite, Node's TypeScript support and a local TPM checkout. It does not require API keys. The code blocks labeled **Checkpoint** are complete files. Shell commands run in the lab unless marked as installation examples. The optional recovery profile disables upstream program replay and is unsuitable for a shared server without review.

## Clean up the lab

Run these commands only inside the disposable Bash shell from step 1. The guards keep cleanup restricted to its two explicit sockets. Never issue a bare `tmux kill-server` in your normal shell. Keep the lab directory for inspection or remove that specific temporary directory later. Exit the temporary shell to restore your original environment.

```bash
if test -n "${LAB:-}" && test "$HOME" = "$LAB/home" && test -f "$LAB/tmux-agentdock/agentdock.tmux"; then
    for socket in "$LAB/sock" "$LAB/restart"; do
        if test -S "$socket"; then tmux -S "$socket" kill-server; fi
    done
fi
```

## Maintain the specification

Write all documentation in English, including plans, tutorials, API references, captions, and comments in code examples. Preserve exact commands, identifiers, and quoted program output.

Use the [roadmap](.plan.md) and [contract owners](contracts/README.md) to find the authoritative chapter. `project-impl-spec` owns the tree, `project-impl-plan` details a selected `.plan.md`, `project-impl-build` writes its declared files, and `project-impl-review` checks them against the source. Review the proposed defaults and verify the actual target platforms before freezing a version.
