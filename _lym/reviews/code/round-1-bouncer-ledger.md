---
round: 1
ledger:
  - key: ssh-step-uses-real-user-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: third-walk-against-two-walk-cap
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: farm-test-change-missing-from-description
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: bashrc-denial-row-wrong-step
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: creel-daemon-cgroup-share-unsourced
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: split-strace-lines-unreported
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings.
The one that gates is the survey's ssh step reading the real user's `~/.ssh` through the password database.
The third, partial walk is for the run's parent to rule, since no change to the diff closes it.
The rest concern the report's accuracy and the change description.
