---
round: 1
ledger:
    - key: redfirst-build-holds-no-gate-slot
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: redfirst-build-misses-gate-child-env
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: redfirst-build-trigger-wider-than-d10
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: redfirst-build-timeout-reads-as-exit-1
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: redfirst-root-mismatch-says-no-test-ran
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tiersvalue-drops-language-without-tiers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: redfirst-help-overstates-load-failure
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: no-declared-build-refusal-undocumented
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 findings centre on the red-first worktree build in `internal/gatecli/redfirstcheckout.go`:
it runs outside the gate's slots and without the gate's child environment.
The rest are LOW: failure wording, the language line of `TiersValue`, help and doc text,
and the build trigger's difference from D10, which is the run's parent's call.
