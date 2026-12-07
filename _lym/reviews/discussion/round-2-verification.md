---
round: 2
entries:
  - key: farm-placed-worktree-lacks-environment
    status: closed
    finding: F1
    reason: "Uncommitted fix in _lym/discussion/decision-record.md: D10 runs gate.build in the worktree when root node_modules or .venv is missing, and D2, D17 and the D10 acceptance criterion carry the farm case."
  - key: npm-ci-removes-node-modules-under-concurrent-run
    status: closed
    finding: F2
    reason: "Uncommitted fix in _lym/discussion/decision-record.md: D2 guards npm ci by the hidden lock and states the lock-change bound, carried into D10, D17, its review criterion and the D14 test."
---
