---
round: 2
ledger:
  - key: loomcli-serial-tests-without-parallel-or-state-comment
    rounds: [1]
    status: resolved
  - key: parallel-test-count-overstated
    rounds: [1]
    status: resolved
---

Round 1 raised both keys.
Round 2's review marks both resolved and raises no new finding.

- `loomcli-serial-tests-without-parallel-or-state-comment` (F1):
  every top-level test in `internal/loomcli` now runs in parallel or names the process-global state it touches,
  and the change description lists the serial classes.
- `parallel-test-count-overstated` (F2):
  the change description states the corrected count, and commit `aad2a157e` states it too.
