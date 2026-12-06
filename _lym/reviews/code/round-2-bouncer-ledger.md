---
round: 2
ledger:
    - key: config-area-exemption-host-git
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: relay-test-cannot-tell-inside-run
      rounds:
        - 1
      status: resolved
    - key: beam-start-call-timeout
      rounds:
        - 1
      status: resolved
    - key: slug-with-all-misleading-refusal
      rounds:
        - 1
      status: resolved
    - key: concurrent-starts-cross-envelopes
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unused-area-file-warning-repeats
      rounds:
        - 1
      status: resolved
    - key: boot-without-area-file-way-forward
      rounds:
        - 1
      status: resolved
    - key: wakeups-background-misses-wait
      rounds:
        - 1
      status: resolved
    - key: read-cap-keeps-wrong-end
      rounds:
        - 1
      status: resolved
---
Round 1 raised nine findings; round 2 resolved seven of them.
`config-area-exemption-host-git` stays open as BLOCKING: the `lym config area` exemption still lets a host shell run git in the agent-written Bolt checkout.
`concurrent-starts-cross-envelopes` stays open as LOW: the overlap is refused, but the per-worktree output file is still shared once a start ends.
