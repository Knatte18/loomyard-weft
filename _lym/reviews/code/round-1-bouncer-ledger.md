---
round: 1
ledger:
  - key: merge-danger-understates-door-and-radius
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: signalled-build-shell-crash-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: idle-host-evidence-wrong-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: build-rerun-refusal-silent-on-stderr
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-budget-rerun-discarded-load-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: runlog-crash-field-docs-tier-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dotnet-hub-doc-omits-build-rerun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tierexitcode-doc-tier-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: unrequested-farm-followup-rewording
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 raised the first set of findings.
The gating one is the untested path where the build shell itself dies of a crash signal.
The rest concern the change description, stderr and load-read behaviour around reruns, and stale or unrequested doc text.
