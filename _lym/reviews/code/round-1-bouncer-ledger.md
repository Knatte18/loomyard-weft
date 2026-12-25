---
round: 1
ledger:
    - key: join-test-earlier-revision-premise
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: unconnected-tailscale-blocks-farm-on
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: wakeup-list-stale-address-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: feed-end-leaves-child-processes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: feed-loop-window-query-outside-try
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-shutdown-leaves-farm-without-feed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: send-only-discovery-port-failure-unrecorded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: list-running-starts-nothing-check-not-shown
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: peer-join-pattern-names-scheduled-task
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: feedsstatus-doc-says-registered
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with ten findings, all open.

The tree is red: the Windows setup revision bump to 5 left a case in `internal/peercli/join_test.go` that still treats revision 4 as feeding no tailnet status.

The one behaviour finding that needs a changed approach is in `lymnet/peerengine/windowshost.go`: a tailscale that is logged out or stopped holds back the farm window.
Its proposed fix also moves the SSH port check into the farm's feed loop, which is new text no reviewer has seen.

The other findings are local: feed process handling, failure reporting, and stale wording in pattern and doc comments.
One finding leaves a choice to the run's parent: whether a reading of WSL's source is enough to show that listing running distributions starts none, or whether the operator checks it on Windows.

Nothing in the review ran on Windows.
