# An implementer reads every file a long card target list names

`webster-card-target-read-cost` · Task · enhancement, weaver, webster, stencil · running · Code-Burler-Review

## Seen (gate-target-list-read-cost, Darn-Write)

Issue #394's own symptom: the implementer is told to read every file the card's target list and `Uses:` list name before it edits, so a card with a long target list costs a large read before any work.
Weaver, the hub's implementer, carries the rule in `contracts/stencils/weaver/weaver-template-batch.md`; Webster's `webster-body-implementer.md` holds the same rule.
`gate-target-list-read-cost` shortens the gate's own target-list lines only, and leaves this read rule as it is.

## Idea

Bound what the implementer reads for a long target list, such as the files the card changes in full and the rest on demand, or a card size limit at Plan.