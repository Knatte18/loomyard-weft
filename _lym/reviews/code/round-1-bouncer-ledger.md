---
round: 1
ledger:
    - key: halted-leader-loses-queue-place
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: lone-gate-no-failing-run-loses-place
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: finalize-gate-still-falls-back-to-local-host
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: chain-reruns-have-no-wait
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unnamed-solo-landings-ahead-of-waiting-runs
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: stale-pre-verify-comments-in-finalize-go
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: stale-pattern-landing-background
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: package-doc-contradicts-gate-mark
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: stale-overview-mark-and-pre-verify-text
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: killed-gate-call-read-as-judged-no-code
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: halt-text-claims-reruns-on-bisection-path
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened eleven findings.
The heaviest concern the task's three goals: a run keeping its queue place (the halted leader and the lone gating run both lose it), and Finalize never falling back to the local host for its landing gate (not built).
The chain reruns also run with no wait between them.
Solo landings that still go ahead of waiting runs need a ruling from the run's parent.
The remaining findings are stale or contradictory text and two low-severity points on how a gate failure with no failed run is detected and described.
