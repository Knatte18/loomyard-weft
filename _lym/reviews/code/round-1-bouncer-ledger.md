---
round: 1
ledger:
  - key: eagain-start-retry-lost-under-freeze-verb
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: freeze-hold-time-counts-against-stall-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: quarry-delta-git-runs-unfrozen
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: orphaned-start-refusal-missing-from-cause-lists
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merge-danger-freeze-length-misdescribed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: signal-exit-status-differs-under-verb
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unfrozen-exceptions-justified-by-wrong-property
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: repository-programs-rule-omits-direct-run-cases
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review found that the diff does what the Aim asks for at its centre, and raised nine findings: four MEDIUM, four LOW and one NIT.

The two gating findings both concern what running git under the freeze verb changes in `runAttempt`: the EAGAIN start retry and the remote stall timer.
The third open design point is quarry's own git spawn behind `planglyph.Delta`, which is left to a choice between routing it through `gitexec` and accepting the gap as a ruling.
The rest are corrections to doc, pattern and summary text.
