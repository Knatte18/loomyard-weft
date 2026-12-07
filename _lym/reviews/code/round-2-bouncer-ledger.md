---
round: 2
ledger:
  - key: ssh-step-uses-real-user-key
    rounds: [1]
    status: resolved
  - key: third-walk-against-two-walk-cap
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: farm-test-change-missing-from-description
    rounds: [1]
    status: resolved
  - key: bashrc-denial-row-wrong-step
    rounds: [1]
    status: resolved
  - key: creel-daemon-cgroup-share-unsourced
    rounds: [1]
    status: resolved
  - key: split-strace-lines-unreported
    rounds: [1]
    status: resolved
---

Round 1 raised six findings, of which the ssh step reading the real user's `~/.ssh` gated.
Round 2 found that one and the report and change-description findings resolved.
The third, partial walk stays open as a non-gating `decision`:
the record's Rulings accept it, and no change to the diff closes it.
