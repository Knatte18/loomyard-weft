---
round: 2
ledger:
    - key: confinement-wrong-root-plain-and-redfirst
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lym-set-env-lost-at-tenter-boundary
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: summary-merge-danger-understated
      rounds:
        - 1
      status: resolved
    - key: drift-capture-moves-baseline-before-confine
      rounds:
        - 1
      status: resolved
    - key: config-read-error-no-way-forward
      rounds:
        - 1
      status: resolved
    - key: rename-check-tenter-failure-blames-tool
      rounds:
        - 1
      status: resolved
    - key: timeout-misses-program-group-without-namespaces
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-for-dropped-confinement-wiring
      rounds:
        - 1
      status: resolved
---
Round 1 raised eight findings: none BLOCKING, three MEDIUM and five LOW.
Round 2 raised three: one BLOCKING and two LOW. Five of the round-1 keys are resolved.

- `lym-set-env-lost-at-tenter-boundary` (F9): card lines, drift steps and rename checks now set lym's variables inside tenter. The gate's own tier commands and build steps do not, and the severity rose to BLOCKING. The fix changes the `NewShellChild` signature and adds a field to `gaterun.Command`.
- `confinement-wrong-root-plain-and-redfirst` (F10): the plain-worktree part is fixed and keeping the worktree placeholder was accepted. What remains is that the check start does not look at the red-first base checkout.
- `timeout-misses-program-group-without-namespaces` (F11): ruled as a documented gap (option (a)). The docs do not yet say it.

The round-2 review's rejected list notes that several `Confine` wirings still have no test that would fail if they were dropped (drift, rename runner, card-verify runner, `websterengine.RecordBatch`). It was not raised as a finding.
