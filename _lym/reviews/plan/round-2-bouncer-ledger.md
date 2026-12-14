---
round: 2
ledger:
    - key: hubs-filter-lost-on-refresh
      rounds:
        - 1
      status: resolved
    - key: panelrequest-lacks-layout
      rounds:
        - 1
      status: resolved
    - key: hub-guards-only-on-root-route
      rounds:
        - 1
      status: resolved
    - key: idle-bound-no-initial-time
      rounds:
        - 1
      status: resolved
    - key: state-token-written-before-bind
      rounds:
        - 1
      status: resolved
    - key: htmx-responsehandling-order
      rounds:
        - 1
      status: resolved
    - key: gone-line-never-rehidden
      rounds:
        - 1
      status: resolved
    - key: testrun-unreachable-beforeexec-row
      rounds:
        - 1
      status: resolved
    - key: root-long-omits-view
      rounds:
        - 1
      status: resolved
    - key: testlisthubs-fixture-order
      rounds:
        - 1
      status: resolved
    - key: watchserver-file-unnamed
      rounds:
        - 1
      status: resolved
    - key: reexec-server-never-reaps-children
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: serve-test-real-time-hang
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised eleven findings on browser behaviour, server guards and timing, and tests. Round 2 reports all of them resolved in the changed cards.

Round 2 raised two new BLOCKING findings, both around card 7's `serve`:

- **Child reaping (cards 5 and 7):** no card calls `proc.ReapInheritedChildren` after the view server's self re-exec.
- **Serve test timing (card 7):** `TestViewServe_HoldsOneServerAndEndsIdle` runs a 3 s idle bound against an unstated `LockWait`, so the second `serve` can take the lock and hang the test.

The htmx 2.0.4 behaviour that was unverified in round 1 was read in the unminified file in round 2 and matches what card 4 says.
The round 2 review also noted some below-BLOCKING points outside the changed hunks without raising them; they are not ledger entries.
