---
round: 2
ledger:
  - key: eagain-start-retry-lost-under-freeze-verb
    rounds: [1]
    status: resolved
  - key: freeze-hold-time-counts-against-stall-bound
    rounds: [1]
    status: resolved
  - key: quarry-delta-git-runs-unfrozen
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-blast-radius-understated
    rounds: [1]
    status: resolved
  - key: orphaned-start-refusal-missing-from-cause-lists
    rounds: [1]
    status: resolved
  - key: merge-danger-freeze-length-misdescribed
    rounds: [1]
    status: resolved
  - key: signal-exit-status-differs-under-verb
    rounds: [1]
    status: resolved
  - key: unfrozen-exceptions-justified-by-wrong-property
    rounds: [1]
    status: resolved
  - key: repository-programs-rule-omits-direct-run-cases
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings: four MEDIUM, four LOW and one NIT.
The two gating ones concerned the EAGAIN start retry and the remote stall timer under the freeze verb.

Round 2 found eight of them resolved and raised nothing new.
The one left open is quarry's own git spawn behind `planglyph.Delta`, which runs outside `gitexec` and so unfrozen.
The ruling arbiter-r1-1aebb4 accepts the gap, and no entry added to the decision record records it.
It is a decision for the run's parent, not a gating finding.

The round 2 review also recorded an unfiled, unverified observation about `gitCommandLine` inside a worktree-code tent that has no `Session`.
It has no ledger key.
