---
round: 2
ledger:
    - key: card16-moved-tests-keep-lym-uses
      rounds:
        - 1
      status: resolved
    - key: card11-guard-refusal-trigger-undefined
      rounds:
        - 1
      status: resolved
    - key: card9-release-answer-via-farm-channel
      rounds:
        - 1
      status: resolved
    - key: card18-forced-command-unknown-role
      rounds:
        - 1
      status: resolved
    - key: card8-layoutof-test-caller-missed
      rounds:
        - 1
      status: resolved
    - key: card16-atomic-write-mode-change
      rounds:
        - 1
      status: resolved
    - key: card8-protocol-doc-keeps-moved-layout
      rounds:
        - 1
      status: resolved
    - key: card16-gocmdenv-local-left-test-only
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised seven findings, about the move's compile path (cards 16 and 8), contracts between cards that did not line up (cards 9, 10, 11, 15 and 18), a file mode and a package doc. The round 2 review reports all seven resolved.

Round 2 raised one finding: card 16 moves the only two production callers of `gocmdenv.Local` to a copy in `farmcaller` and no card deletes the root function, which leaves it with test callers alone. It is marked mechanical because the finding text states the targets and the test rows to change.
