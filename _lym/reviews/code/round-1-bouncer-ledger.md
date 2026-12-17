---
round: 1
ledger:
  - key: importers-vet-skips-cross-module
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: redfirst-nested-module-run-from-root
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: testmain-guard-marker-marks-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: diff-names-another-task
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: plan-spec-names-one-tier-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-pattern-kit-sentences
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-netdirs-spawn
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

## Round 1

Seven findings, all open.

The two gating ones share a theme: gate code that treats the repository as one Go module, now that `lymnet/` is a nested module.
The importers vet run lists dependents one module at a time, and red-first spells a `lymnet` test as a root-module package.
The review marks parts of the red-first finding unverified: the path was read and not run.

The five others are text corrections: a guard marker with no effect, another task's name in the diff, the plan spec and two pattern sentences naming only the root module's test kit, and two packages missing from the overview tree.
