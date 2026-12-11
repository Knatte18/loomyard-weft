---
round: 1
ledger:
  - key: overview-stale-reflection-lines
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: buildreflectionspec-shape-assertions-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: preflight-exempt-comment-archive-move
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: driver-stencil-promises-reflection
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four keys.

- overview-stale-reflection-lines (F1): `docs/overview.md` lines 713, 1675 and 1993 still describe the per-run reflection that the stub removes.
- buildreflectionspec-shape-assertions-lost (F2, gating): deleting `reflect_test.go` dropped the Spec-shape and note-list assertions on the kept `buildReflectionSpec` and `renderNoteList`, and no commit carries a `Loosened-Check:` trailer. The finding text lists the assertions to restore in `spec_test.go`, so the fix is mechanical.
- preflight-exempt-comment-archive-move (F3): the doc comment at `internal/preflight/preflight.go:22` describes an archive move that no longer happens.
- driver-stencil-promises-reflection (F4): line 188 of `contracts/stencils/shed/shed-template-driver.md` promises a reflection that no longer runs.
