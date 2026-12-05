---
round: 1
ledger:
    - key: heldtickets-samefile-misses-reused-inode
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: acquirewithin-unbounded-wait-and-double-close
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: recreated-ticket-removal-untested
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
---
Round 1 raised three findings.
The recreated-ticket check in `heldTickets` (`internal/gateslot/priority.go`) compares only device and inode, which ext4 reuses and Windows never differs, so it misses a recreated ticket; this is the one blocking finding.
`TestAcquireWithin` in `internal/kwinplace/runner_test.go` waits on a channel without a bound and closes it in a way a second call can panic.
The recreated-ticket removal has no seam for a test to pin it; that choice belongs to the run's parent.
