---
round: 1
ledger:
    - key: idle-at-question-not-quiet
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: teardown-child-discard-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: await-run-lock-pass-rationale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: end-before-session-down-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: cancel-archive-tags-doc-handoff
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: discarding-remove-doc-leans-on-remove
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened six findings.

The main one is that a goal point is missing. An unpaused run whose agent is idle at a question is not read as quiet by `fabric remove`, and no ruling or later addition to the record drops the point. Its fix adds behaviour through an idle reading whose package and import legality are unverified, so the result needs a fresh review.

The teardown child's discard of a task branch, locally and on origin, has no test.

The rest are doc comments in `internal/pairteardown/skip.go`, `internal/battencli/cancel.go` and `internal/fabricengine/remove.go`.

The review rejected two candidate concerns: the `two-way` door for the `discard_task` key, and passing a paused holder at once during `lym reed down`.
