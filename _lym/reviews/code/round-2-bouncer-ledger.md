---
round: 2
ledger:
    - key: network-module-rule-third-interface
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: machine-mail-standin-take-settle-uncontracted
      rounds:
        - 1
        - 2
      status: resolved
    - key: deliver-lookup-failure-final-refusal
      rounds:
        - 1
        - 2
      status: resolved
    - key: link-reader-host-call-rate-uncredited
      rounds:
        - 1
        - 2
      status: resolved
    - key: settle-swallows-daemon-refusals
      rounds:
        - 1
        - 2
      status: resolved
    - key: link-mail-requires-slack
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: returned-then-delivered-double-notice
      rounds:
        - 1
        - 2
      status: resolved
    - key: unopened-link-meeting-clears-mail
      rounds:
        - 1
        - 2
      status: resolved
    - key: farmwire-doc-omits-mail-frames
      rounds:
        - 1
        - 2
      status: resolved
    - key: doc-comments-name-relay-only-carrier
      rounds:
        - 1
        - 2
      status: resolved
    - key: merge-danger-blast-radius-understated
      rounds:
        - 1
        - 2
      status: resolved
    - key: double-carrier-post-time-id-clash
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened eleven findings. Round 2 resolved nine of them.

Open after round 2:
- The ruled reword of the network-module rule ("two interfaces" to "its interfaces") did not land in pattern/PATTERN-network-module.md or PATTERN.md. The fix is mechanical.
- Peer-link mail still needs Slack. This is a LOW decision finding held for the parent.
- New in round 2: a message both carriers bring is refused as an id clash, because the link passes the sending creel's post time and the relay passes the Slack timestamp. The fix changes the dedupe contract in DeliverMachine, so it needs a fresh review.
