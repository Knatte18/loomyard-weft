---
round: 1
ledger:
  - key: goal-waiting-process-fixes-unbuilt
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: goal-profiles-and-before-after-figures-missing
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: objectcachesize-comment-figure-and-inferred-cause
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: ref-only-reads-restart-idle-wait
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: idle-release-right-after-read
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opens five keys.

The two BLOCKING ones measure the change against the decision record's Goal.
The diff bounds and idle-releases go-git's object cache in `internal/gitrepo` only, so processes that only wait get no fix, and the Goal's heap profiles and before/after figures are missing.
The record carries nothing that narrows the Goal.
Both need the parent: further work, or a ruling.

The other three are local to `internal/gitrepo/gogit.go` and the change description:
a doc comment quoting a misstated incident figure with an attribution inferred rather than profiled,
ref-only reads restarting the idle wait,
and a release that can fire right after a read.
