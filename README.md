# tmux-agentdock implementation specification

This repository maps how to build [tmux-agentdock](https://github.com/JeanphiloGong/tmux-agentdock), a tmux plugin for Codex and Pi. It contains plans, not installed software or finished tutorials. The plugin source lives in a separate repository.

Start with [how the plugin fits into tmux](integration/host/v0/.plan.md). The [roadmap](.plan.md) lists every version, its prerequisites, and the source revisions behind the plan.

## Find a workflow

| Question | Plans |
| --- | --- |
| How does the plugin load without the author's dotfiles? | [Integration](integration/.plan.md) and [plugin host](integration/host/.plan.md) |
| Which conversation belongs to this pane? | [Codex notification hook](integration/codex/.plan.md) and [Pi extension](integration/pi/.plan.md) |
| How do I branch the current conversation to the right or below? | [Workflows](workflows/.plan.md) and [fork](workflows/fork/.plan.md) |
| What finished while I was in another window? | [Notifications and history](workflows/activity/.plan.md) |
| How do I return to a recent conversation? | [Jump and menu](workflows/navigation/.plan.md) |
| What can survive a tmux restart? | [Optional recovery](workflows/restore/.plan.md) |

## How plans become tutorials

1. **Spec:** `project-impl-spec` defines the roadmap and [contract owners](contracts/README.md). Numbers order the topics; stable IDs identify dependencies.
2. **Plan:** `project-impl-plan` details one existing version against the pinned sources. Resolve open decisions before treating them as requirements.
3. **Build:** `project-impl-build` writes only the documents listed under `files` for an approved plan. V0 describes the design; V1 and later describe implementation. These are local milestones, not plugin release tags.
4. **Review:** `project-impl-review` checks the documents against the source and the approved plan. Record the reviewed baseline before advancing the pointer in the roadmap.

The hidden `.plan.md` files are part of the repository. A planned filename is not a link to a missing lesson.
