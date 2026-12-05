# A webster implementer reads every file a long card target list names

`webster-card-target-read-cost` · Note · enhancement, webster, stencil

## Seen (gate-target-list-read-cost, Darn-Write)

Issue #394's own symptom: `webster-body-implementer.md` tells the implementer to read every file the card's target list names, so a card with a long target list costs a large read before any work.
`gate-target-list-read-cost` shortens the gate's own target-list lines only, and leaves this read rule as it is.

## Idea

Bound what the implementer reads for a long target list, such as the files the card changes in full and the rest on demand, or a card size limit at Plan.