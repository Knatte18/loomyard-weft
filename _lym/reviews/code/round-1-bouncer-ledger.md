---
round: 1
ledger:
  - key: tented-merge-answer-assertions-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gatecli-over-60s-bar-unexempted
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-claims-every-assertion-kept
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings. The review reports the `internal/fabricengine` folds as sound.

- `tented-merge-answer-assertions-dropped` (F1): `internal/creelcli/smoke_broker_hostruns_test.go` lost the only assertions that a merge step's `unresolved` paths and `committed` field cross the broker. The finding text gives the exact edits. This is the gating finding.
- `gatecli-over-60s-bar-unexempted` (F2): `internal/gatecli` is reported at 70.6 s against the 60 s goal, and the record's added entry retires only the `internal/fabricengine` bar. The review defers it to the run's parent.
- `summary-claims-every-assertion-kept` (F3): `_lym/landing/summary.md` says every assertion is kept, which the diff contradicts. Its wording depends on how F1 is settled.
