---
round: 1
ledger:
  - key: unrun-moved-tests-leave-tier-green
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: hub-farm-toolchains-lack-uv-node
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: upkeep-stencil-omits-capability-skips
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-test-moved-test-local-failure
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-skipped-tier-not-carried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-flag-appended-after-args
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: moved-build-failure-names-no-log
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merged-record-keeps-farm-counts
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: upkeep-doc-omits-capability-skips
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: toolskipped-doc-omits-capability-skips
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wanttoolskips-comment-omits-capability-skips
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opens the record.
The main defect is in moving farm-skipped tests to this machine: when they cannot run here, the tier still exits 0.
The related gaps are missing tests for a local failure and for a pass that must not be carried.
The remaining findings concern argument order, the merged record, a log name, wording that omits capability skips,
and a hub config choice that belongs to the run's parent.
