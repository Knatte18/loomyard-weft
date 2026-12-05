---
round: 2
ledger:
  - key: guard-test-runs-twice-in-edited-share
    rounds: [1]
    status: resolved
  - key: test-file-edit-selects-by-file-tier-not-package
    rounds: [1]
    status: resolved
  - key: vet-does-not-count-assertion-removed
    rounds: [1]
    status: resolved
  - key: plan-spec-and-test-speed-describe-old-card-gate
    rounds: [1]
    status: resolved
  - key: covered-package-pass-transitive
    rounds: [1]
    status: resolved
  - key: edited-tier-selection-widens-past-tier1
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings.
Round 2's review marks F1 to F5 resolved, mapped in order to the first five keys above.
F6 stays open as round 2's F1: the edited-tier closure still takes every eligible tier above tier0, tmux tier included.
The parent ruled it in scope, and the review rates it LOW, class `scope`.
