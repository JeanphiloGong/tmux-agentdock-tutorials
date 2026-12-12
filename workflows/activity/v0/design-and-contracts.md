# Which events belong in recent activity?

A Codex reply arrives while Pi is retrying a request. The user needs a way back to the finished conversation, not one notification per internal attempt. The original [notify hook](https://github.com/JeanphiloGong/nvim-config/blob/df5f888436ca77a2d1ab745605895c388b9df394/tmux/bin/codex-tmux-notify) writes a summary, pane state, a shared status slot and a TSV history. The new example separates conversation ownership from the decision to announce it.

## Proposed completion and privacy rules

Accept a [routed Codex turn](../../../integration/codex/v0/design-and-contracts.md) or a [non-aborted Pi settlement](../../../integration/pi/v0/design-and-contracts.md) with a persisted reference. A stop can follow an error. Say **settled**, not **succeeded**. Ignore Pi's intermediate `agent_end`, missing identities and explicit aborts. These are tutorial choices; a different error or cancellation policy requires a new design decision.

Keep the last 12 distinct conversations in a server option, newest first. Store the provider, pane, job, generation where applicable, an opaque selection token and a digest of the provider identity. Do not copy prompts, replies or file paths into history. The pane association still contains a reference, and the digest is not encryption. Users sharing the server can read its options. Closing the server drops activity; recovery is not an archive.

## Ordering and failure

Publish identity first. Under the [host lock](../../../integration/host/v1/api.md), read history, replace the matching conversation, prepend the new target, cap the list, then update the server option once. Arrival under the lock determines recency, not the provider's clock. A duplicate delivery refreshes one entry and may alert twice; this is not exactly-once delivery. Muting the display keeps history. A failed display cannot roll back history; failed history storage cannot invalidate a valid pane association.

Example: events A, B, A leave rows A, B. A previously opened menu for the older A must revalidate its token, not select by list position. A retry without settlement adds nothing. Review retention, summary privacy and error semantics before production use. [V1](../v1/implementation-spec.md) supplies the consumer that `publish` already knows how to find.
