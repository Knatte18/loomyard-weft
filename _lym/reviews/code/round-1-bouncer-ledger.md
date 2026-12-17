---
round: 1
ledger:
  - key: tenter-probe-cause-worked-around
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: check-docs-still-say-tenter-started-once
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tent-git-writes-launch-rule-misses-missing-layer-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: replaced-binary-subtest-restores-tenter-only-on-success
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings and none gates.

- `tenter-probe-cause-worked-around` (F1): tenter v0.10.0's namespaces probe mounts its own binary by the `/proc/self/exe` name, which fails after the binary is renamed over. The diff starts tenter again on the starts lym waits on; pane launches and revivals stay exposed. The probe is outside this repository, so the call is the parent's.
- `check-docs-still-say-tenter-started-once` (F2): stale "once" in the docs of the checks that now retry.
- `tent-git-writes-launch-rule-misses-missing-layer-refusal` (F3): the pattern background's launch and revival rule omits the new refusal.
- `replaced-binary-subtest-restores-tenter-only-on-success` (F4): the new subtest needs `t.Cleanup` to restore the shared tenter copy.
