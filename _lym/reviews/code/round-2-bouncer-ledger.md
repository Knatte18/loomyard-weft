---
round: 2
ledger:
  - key: park-lift-releases-beam-shape-parts-before-beam
    rounds: [1]
    status: resolved
  - key: park-lift-overrides-hand-set-draft
    rounds: [1]
    status: resolved
  - key: cross-machine-replay-lift-and-filing-leave-part-draft
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: filed-notice-trailing-clause-ambiguous
    rounds: [1]
    status: resolved
---
Round 1 opened four keys against the new park-lift release of raddle-filed draft parts.
Round 2 resolves three of them:

- `park-lift-releases-beam-shape-parts-before-beam` is resolved: `writeRaddleStore` sets `HeldForBeam` for the beam shape, and `releaseUnparkedRaddleParts` skips a held part until the project is a beam.
- `park-lift-overrides-hand-set-draft` is resolved: the lift releases only a draft with no release stamp.
- `filed-notice-trailing-clause-ambiguous` is resolved: `raddleFiledNotice` now gives each clause its own subject.

`cross-machine-replay-lift-and-filing-leave-part-draft` stays open.
Ruling arbiter-r1-51b9b4 settled it as option (a), which documents the gap.
The ordered doc sentence is still missing from the Park section of `internal/boardengine/doc.go`, so round 2 files it as a MEDIUM `scope` finding.
The fix is mechanical: the review gives the exact replacement lines.
