---
round: 1
ledger:
  - key: merge-target-fetch-under-weft-write-lock
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: lock-order-flip-deadlock-with-base-binaries
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: decision-add-one-second-return-not-shown
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: no-before-after-step-timings
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: weft-replay-lock-order-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: retry-write-lock-release-before-push-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: retry-fetch-failure-preempts-deferral-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: bolt-retry-fetch-first-order-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new.

The open work falls into three groups.
One lock-scope gap remains: a merge into its target fetches while holding the weft write lock.
The new push-then-write lock order raises a mixed-binary deadlock question, and the goal's `decision add` timing is neither shown nor measured.
The new lock orders and lock releases lack tests that would fail on the old behaviour, and one doc comment omits that a failed fetch pre-empts the deferral.
