---
round: 2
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
      status: resolved
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unnamed-solo-landings-ahead-of-waiting-runs
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: stale-pre-verify-comments-in-finalize-go
      rounds:
        - 1
      status: resolved
    - key: stale-pattern-landing-background
      rounds:
        - 1
      status: resolved
    - key: package-doc-contradicts-gate-mark
      rounds:
        - 1
      status: resolved
    - key: stale-overview-mark-and-pre-verify-text
      rounds:
        - 1
      status: resolved
    - key: killed-gate-call-read-as-judged-no-code
      rounds:
        - 1
      status: resolved
    - key: halt-text-claims-reruns-on-bisection-path
      rounds:
        - 1
      status: resolved
    - key: lock-free-pre-verify-halts-on-no-failing-run
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: bounded-rerun-halt-drops-run-from-batch
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened eleven findings on the task's goals (a run keeps its queue place, Finalize never gates its landing on the local host), on the unwaited chain reruns, on unnamed solo landings and on stale text.
Round 2 found ten of them resolved.
The solo-landing one stays open, because the line its ruling asks for in the change description is missing.

Round 2 opened two BLOCKING findings, both about the halt on a gate failure with no failed run.
The halt now also fires in the lock-free pre-verify, so a run that could have waited for the lock stops instead.
After the bounded reruns the halted leader keeps its join time but is skipped by later lock holders, against the goals and the change's own place claims.
The second of these needs a choice from the run's parent: hold the lock through an outage, or accept the bound and reword the claims.
