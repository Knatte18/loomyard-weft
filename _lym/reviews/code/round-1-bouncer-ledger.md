---
round: 1
ledger:
  - key: beam-start-help-says-handoff-note
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: orchengine-doc-sentence-mixes-handoff-and-note
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: two leftovers of the "handoff" rename, both with the replacement text given by the review.
F1 is in the `startCmd` help in `internal/beamcli/cli.go`; F2 is in the `# Cycle mode` section of `internal/orchengine/doc.go`.
No gating finding.
The review rejected raising "note request" in internal comments, which the change description keeps on purpose.
