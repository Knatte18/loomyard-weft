---
round: 1
ledger:
    - key: lower-tiers-find-no-baseline
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: partial-runs-lower-baseline
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: sleep-sampling-noise-fails-unchanged
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: baselines-settle-before-landing
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: trace-env-overwrite-zeroes-git-census
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: cpu-time-includes-in-test-builds
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: cost-finding-worded-as-time-overrun
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cost-changing-args-leave-ratchet-on
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: second-raise-replaces-live-raise
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: stated-rise-leaves-no-record
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: processes-and-timer-waits-counted-in-part
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: failed-trace-socket-records-zero-git
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: raise-accepts-unusable-names
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: malformed-baseline-record-blocks-report
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: report-help-drops-key-definitions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: cost-line-shown-as-failure-cause
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-isolation-pattern-omits-measurement
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first round: 17 findings, all open.

The main cluster is when baselines are set and what they are compared with: which tiers can judge, which runs may lower a baseline, when a lowering or a stated rise takes effect, and how noisy the sleep figure is. A second cluster is the measurement itself: the overwritten git trace variable, the failed socket and the build CPU time. The rest concerns the raise record, the wording of findings, help text and the pattern document.

The processes-and-timer-waits gap waits on a choice by the run's parent.
