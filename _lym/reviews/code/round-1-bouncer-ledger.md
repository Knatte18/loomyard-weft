---
round: 1
ledger:
    - key: actionconfig-import-set-omits-yamlengine
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-agent-can-rename-action
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: empty-status-withdraws-release
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: replay-lock-refuses-own-wait-strip
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: filing-cannot-move-running-action-wait
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: release-guard-fails-open-without-action-config
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-into-action-issues-advice-unfollowable
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: set-deps-help-omits-actions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: readme-board-definition-omits-actions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: istask-comment-omits-action-kind
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised ten findings, all open.

- The one BLOCKING finding is a declared import set that does not match the code of `internal/actionconfig`.
- The writer guard has two gaps: a rename, and an empty-string status.
- The run and done locks on an action do not let through the board's own rewrites of `depends_on`, in a replay (MEDIUM) or in a filing (LOW).
  The replay fix changes what the lock checks take and what the replay tracks, and the review leaves the rename case unverified, so it needs a fresh review.
- The rest are a release guard that passes with no config, a refusal with advice the caller cannot follow, and three stale texts.
