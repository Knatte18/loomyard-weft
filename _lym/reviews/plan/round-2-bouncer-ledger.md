---
round: 2
ledger:
    - key: squash-rules-in-engine-not-fabriccore
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: builder-call-cap-exceeded
      rounds:
        - 1
      status: resolved
    - key: squash-result-lacks-mutation-record
      rounds:
        - 1
      status: resolved
    - key: fabric-core-background-destroy-only
      rounds:
        - 1
      status: resolved
    - key: board-note-two-labels
      rounds:
        - 1
      status: resolved
    - key: housekeeping-lines-left-false
      rounds:
        - 1
      status: resolved
    - key: important-doc-comment-stale
      rounds:
        - 1
      status: resolved
    - key: skip-switch-false-nothing-to-fold
      rounds:
        - 1
      status: resolved
    - key: baseline-refusal-way-forward
      rounds:
        - 1
      status: resolved
    - key: switch-test-names-no-file
      rounds:
        - 1
      status: resolved
    - key: wrong-background-section-cited
      rounds:
        - 1
      status: resolved
    - key: nil-seam-branches-unreachable
      rounds:
        - 1
      status: resolved
    - key: detached-head-branch-unreachable
      rounds:
        - 1
      status: resolved
    - key: commitapart-must-make-m1
      rounds:
        - 1
      status: resolved
    - key: gitrepo-doc-no-write-list
      rounds:
        - 1
      status: resolved
---
Round 1 raised 15 findings. Round 2's review resolved 14 of them, F1 and F3 to F15.

F2 stays open as F16. The outcome decisions now sit in `fabriccore.BoltSquashRule`, but the owed push, the pull and the closing pull still run as field readers. They are not listed actions with runners, so the rule's action list does not hold them. The fix is a design change: new action kinds and runners, and `BoltSquashFacts` loses its read flags.
