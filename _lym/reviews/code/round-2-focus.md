---
round: 2
focus:
  - "internal/boardengine/board.html isRunStatus and its caller that offers Release: does a status of the form `<state> · <producer> · <detail>` count as run-held the way boardengine.RunStatusProducer counts it, so no Release is offered at the Weave row, which boardserve/write.go refuses?"
  - "Every remaining reader of the board status string outside Go (viewer page scripts, docs, stencils): does any split or match it as exactly two fields and so mishandle the three-field status written at the implementer row?"
  - "Docs and comments that describe the run-status form or name the implementer row (boardengine and loomcli package docs, driftengine doc, docs/overview.md, the overview diagram): do they match the Weave row name and the optional display-only third field?"
---

Focus targets the viewer page's status parsing and the rename's leftover prose.
