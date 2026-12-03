---
round: 1
ledger:
  - key: stays-local-sentence-overclaims-plain-worktree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: host-field-comment-empty-reads-gate-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two comment-accuracy findings in `internal/gatecli`.
The gating one says the `doc.go` sentence on the stays-local line promises a line for local tier runs that print none, such as in a plain worktree.
The other says the `host` field comment in `cli.go` claims an empty `--host` always reads `beam.gate_host`.
Each finding gives its replacement text, so both fixes are mechanical.
