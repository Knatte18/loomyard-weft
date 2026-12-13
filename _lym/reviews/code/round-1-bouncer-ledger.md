---
round: 1
ledger:
  - key: smoke-5s-cap-bounds-tented-join
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: rubric-config-bullet-misses-foreign-repo-keys
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-omits-rubric
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened three keys.

- `smoke-5s-cap-bounds-tented-join` (F1, gating): the lowered cap in the broker smoke test is also the tented join cap, so steps 5 and 10 depend on a host runner recording a result or listing its strand within 5 seconds. The proposed fix changes how those steps wait, and leaves runner timing and the hardened steps' ability to fail unverified.
- `rubric-config-bullet-misses-foreign-repo-keys` (F2): the new Plan-Review bullet reads a config value only against validating code, which a hub on another repository does not hold for a lym key.
- `merge-danger-blast-radius-omits-rubric` (F3): the landing summary's blast radius names `claudeengine` alone, while the diff also changes the Plan-Review rubric.
