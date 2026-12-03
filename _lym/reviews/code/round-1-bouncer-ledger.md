---
round: 1
ledger:
    - key: hub-side-language-branches
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: dotnet-sdk-read-from-listener-cwd
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unrestored-dotnet-project-sent-to-farm
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: disk-readonly-assertion-loosened-without-trailer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: robustness-fixes-outside-board-entry
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: child-marker-token-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: nuget-marker-last-install-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-blast-radius-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dependency-walk-fails-whole-on-one-file
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-vstest-counter-not-reset-per-invocation
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: exact-version-per-helper-test
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-language-narrow-test
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lymfarm-doc-names-go-directory
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: farmserve-run-doc-names-go-directory
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gatecli-farm-run-doc-go-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gatecli-stale-go-and-modules-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round.
The gating weight is in the language seam: the farm side keys languages by table, while the hub, wire and gatecli side branches on them.
Two further correctness findings concern which .NET runs are sent to the farm: the SDK version the run carries, and projects without a current restore.
Test findings cover a loosened assertion, two untested behaviours and two narrow tests.
The rest are the change description's merge danger lines, stale docs and comments, and a scope question for the run's parent.
