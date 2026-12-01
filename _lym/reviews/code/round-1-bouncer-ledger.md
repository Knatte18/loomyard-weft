---
round: 1
ledger:
  - key: timed-window-covers-heavy-tree-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: hub-cap-not-lowered-to-4096
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: memory-goal-unmeasured-under-bound
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: no-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: inprocess-rungate-subtest-outside-bound
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: drains-rows-second-farm-under-parent-units
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farmroute-host-check-lacks-stderr
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: empty-farm-wait-timeout-names-no-holder
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: copyexecutable-doc-overstates-mode
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, none BLOCKING.
The one gating finding is the one-minute clock in the "a launch that fails exits 1 at once" subtest, which starts before the heavy-tree wait.
Two `decision` findings, the unlowered hub cap and the missing figure under the bound, are the parent's to rule.
The rest are local test-harness corrections whose text fixes the result.
