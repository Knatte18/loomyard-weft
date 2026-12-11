---
round: 1
ledger:
    - key: dropped-message-rehandled-next-read
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: drop-leaves-asker-waiting
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: attempt-bound-per-message-not-per-read
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: transient-faults-dropped-immediately
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: cadence-claims-mismatch-dobby-loop
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: post-send-failure-reported-as-drop
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: drop-event-missing-untagged-run-slug
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 (first round) of the code review of the bounded mailbox-read change in `internal/autonomyengine/mailbox.go`.

- dropped-message-rehandled-next-read (F1, BLOCKING design): a drop records nothing, so when a later message in the same read fails, the unacknowledged read hands the dropped message back and it is re-dropped or sent after being reported dropped.
- drop-leaves-asker-waiting (F2, MEDIUM design): a dropped orch reply keeps its Forwards entry and its original held; a dropped question stays open with no unanswered settlement.
- attempt-bound-per-message-not-per-read (F3, MEDIUM design): N messages failing under one cause hold the read for 2N+1 reads, enough at two messages to pass StaleAfter.
- transient-faults-dropped-immediately (F4, MEDIUM design): failsEveryRetry treats creel refusals and orch-not-recorded as permanent, though both arise from transient faults.
- cadence-claims-mismatch-dobby-loop (F5, MEDIUM consistency): comments, doc.go, paths.go StaleAfter and the landing summary misstate the dobby tick cadence.
- post-send-failure-reported-as-drop (F6, LOW design): addForward/markSent failures after a successful send are retried and reported as drops.
- drop-event-missing-untagged-run-slug (F7, LOW design): drop event uses message.Run without the TaskSlug fallback.
