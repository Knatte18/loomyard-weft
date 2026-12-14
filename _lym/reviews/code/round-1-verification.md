---
round: 1
entries:
  - key: rustfmt-unasked-child-module-rewrites
    status: closed
    finding: F1
    reason: "1637e7106 + 441069864: Step.Run calls putBackUnasked right after Format and before the early return, restoring unasked source rewrites from HEAD; docs/rust-hub.md row and two TestStepRun rows added; a successful put-back is logged, not noted, since formatArrival.tell reports every note as a file left unformatted"
---
