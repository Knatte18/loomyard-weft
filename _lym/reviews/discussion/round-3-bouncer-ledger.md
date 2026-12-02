---
round: 3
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
        - 3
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
        - 3
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: uncommitted-event-line-blocks-pulled-writes
      rounds:
        - 1
        - 2
      status: resolved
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
---
# Cross-round ledger, after round 3

Round 3 raised two findings, both `design` at MEDIUM, both carries.

- F21 carries F18 on `held-set-misses-backlog-while-full-off`: the full-left time is the tick that notices the dip, the gap rule runs on a triage tick only, and the gap bound names no quantity.
- F22 carries F19 on `replay-loss-event-no-writer`: a push that fails after an applied replay loses the replay's losses, and the dobby's catch-up pull has no appender.

Both need a changed decision, so each is `design-wrong` and its fix needs a fresh review.

Resolved this round: F20 (`uncommitted-event-line-blocks-pulled-writes`, D8 commits each line in its own lock hold) and F17 (`outsider-mark-fails-open-on-verdict-write-failure`, D5 writes verdicts before printing issue text).
Every earlier entry stays resolved.
