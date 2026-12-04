---
round: 1
ledger:
  - key: description-extra-failures-never-refuse
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-proof-run-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: dependency-stream-order-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: repeated-farm-toolchain-language
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-doc-partial-dependency-cache
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: frame-cap-refusal-dependency-language
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-extra-toolchains
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hub-farm-toolchains-setting-unset
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: dotnet-lock-file-location
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: nil-spool-skips-staging-removal
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, and every finding in it is open.

The one gating item is the missing test for dependency-stream order between the caller's write and the farm's read.
The other MEDIUM items are a change-description claim about extra-language failures that the farm side does not bear out,
and the whole farm proof runs the decision entry asks for, which were not made.

The lower items cover a repeated language in `gate.farm.toolchains`, two doc passages, one refusal message,
a nil-spool branch, and two matters left to the run's parent: the hub's own `farm.toolchains` setting and the lock file's location.
