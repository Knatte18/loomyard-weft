---
round: 2
ledger:
    - key: outsider-mark-per-issue-separate-read
      rounds:
        - 1
      status: resolved
    - key: config-events-import-cycle
      rounds:
        - 1
      status: resolved
    - key: d2-refusal-test-per-case
      rounds:
        - 1
      status: resolved
    - key: held-set-misses-backlog-while-full-off
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: label-only-upsert-adds-bug
      rounds:
        - 1
      status: resolved
    - key: orch-triage-line-sender-unchecked
      rounds:
        - 1
      status: resolved
    - key: board-lock-no-timeout-github-under-lock
      rounds:
        - 1
      status: resolved
    - key: replay-loss-event-no-writer
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: uncommitted-event-line-blocks-pulled-writes
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: intake-record-lacks-strand-name
      rounds:
        - 1
      status: resolved
    - key: refused-fold-way-forward-is-creel
      rounds:
        - 1
      status: resolved
    - key: d9-status-writes-unclassified
      rounds:
        - 1
      status: resolved
    - key: empty-vs-absent-seen-set
      rounds:
        - 1
      status: resolved
    - key: orch-promotes-note-marked-after-read
      rounds:
        - 1
      status: resolved
    - key: d9-criterion-entry-on-config-event
      rounds:
        - 1
      status: resolved
    - key: role-autonomy-orch-files-no-task
      rounds:
        - 1
      status: resolved
    - key: outsider-mark-fails-open-on-verdict-write-failure
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
# Cross-round ledger, after round 2

Round 1 raised 16 findings, F1 to F16, one key each.
Round 2 resolved 13 of those keys; the three that remain open were reopened as carries.

- F4 reappears as F18: the hold rule misses a bug note filed under a beam already at `full`, and one filed while the dobby was down.
- F8 reappears as F19: loss events cover only the pulls `boardengine` runs, so the board pusher's replay and the dobby's pull still only log.
- F9 reappears as F20: an event line stays uncommitted past its lock hold, and the commit-in-hold has no fabric verb.

F17 is new this round.
It lives in the fix for round 1's per-strand outsider mark, so it takes a new key, and the old key stays resolved.
The verdict write is not ordered before the issue text prints, and a failed write leaves the record without the untrusted issue.
All four open entries need a changed decision, so each is `design-wrong` and its fix needs a fresh review.
