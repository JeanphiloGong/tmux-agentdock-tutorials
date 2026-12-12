# Recover a conversation without replaying a shell command

After a restart, `%3` may identify a completely different pane. The old [Codex snapshot](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-resurrect) stores logical positions. The [layout helper](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-resurrect-state) also rewrites saved process commands. Neither source establishes that Pi can be recovered from a Codex thread ID.

## Choose the safe point

In tmux-resurrect's [save sequence](https://github.com/tmux-plugins/tmux-resurrect/blob/cff343cf9e81983d3da0c8562b01616f12e8d548/scripts/save.sh), `post-save-layout` runs before the script decides whether the file replaces `last` or is discarded. `post-save-all` runs afterward. On the [restore path](https://github.com/tmux-plugins/tmux-resurrect/blob/cff343cf9e81983d3da0c8562b01616f12e8d548/scripts/restore.sh), program replay precedes `post-restore-all`. A late hook cannot retract a command that already ran.

**Proposed opt-in profile:** use a dedicated, trusted layout directory and disable tmux-resurrect program replay with `@resurrect-processes 'false'`. This affects every program on that server. Do not adopt it on a shared setup that depends on normal program restoration. Capture against the final `last` path after saving. No timer, metrics worker, automatic migration, or rewriting of existing layouts. The user must approve the profile and retained metadata before real use.

## Capture and restore boundaries

1. Read the saved layout bytes and hash them. Match ordinary ungrouped pane records by session name, window index and pane index. Require the same directory and a live, validated provider association. Skip ambiguous, missing or ephemeral candidates.
2. Replace one private sidecar atomically. Retain only schema version, digest, position, directory, provider, reference and Pi session ID when applicable. No transcript, command string, tmux pane ID or foreground stamp crosses the restart. A failed refresh must not be mistaken for a new capture.
3. After restoring a layout, require explicit opt-in, a matching digest, and a fresh check of each reference. Map all positions before splitting, because a new split can renumber later panes. Only a shell with no active foreground child is eligible as an anchor.
4. Start a **sibling** beside the restored shell using a fixed provider verb and separate arguments. The visible extra pane is deliberate: this example never sends text to, kills, or replaces a user's shell. Skip already running or previously launched targets. Wait for normal provider evidence before allowing forks and jumps. Do not replay old history.

The sidecar digest detects layout mismatch, not malicious modification or a session change between two byte-identical layouts. A trusted, private directory and an uninterrupted save are prerequisites. Stop concurrent layout changes during capture and restore. A crash between launching a child and recording its marker is not an exactly-once guarantee.

## Review cases

A reused pane number must not win over the saved position. A deleted rollout or changed Pi header must not launch an agent. A second restore of the same snapshot must not duplicate children. A busy anchor must be left untouched. Decide whether a sibling pane, hook-only capture and Pi eligibility fit the product before enabling this feature. [V1](../v1/implementation-spec.md) captures evidence; [V2](../v2/implementation-spec.md) consumes it.
