---
round: 1
ledger:
  - key: update-only-stencil-change-unrecorded
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: changed-help-by-hand-removed-copy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kind-label-comment-omits-changed-verb
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three small findings, none gating.

- `update-only-stencil-change-unrecorded` (F1): a start or resume that meets only changes from a lym update sends no mail and writes no record. The named fix is one Info log line in `internal/loomcli/stencilpins.go`.
- `changed-help-by-hand-removed-copy` (F2): the help of `lym stencil changed` says `by_hand` is true for a removed copy, but the pre-run seeds the copy again before the compare. The named fix rewords that help sentence.
- `kind-label-comment-omits-changed-verb` (F3): a comment in `internal/stencilcli/cli.go` leaves `changed` out of the verbs that run no specs pass.
