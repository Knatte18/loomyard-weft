---
round: 1
ledger:
    - key: reopen-window-setting-read-fails-teardown-resume
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: batten-run-help-omits-no-close-ide-reason
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: overview-reopen-paragraph-lacks-close-window-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: docs-omit-unchanged-run-place-count
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: probe-warning-misnames-missing-detach-client
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: battenprerun-doc-omits-closed-window-case
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised six findings.
The one gating finding is an ordering regression in `reopenWindow` (`internal/battencli/window.go`): the new `batten.close_window` read runs before the attached-client check and fails the resume that finishes tearing down an already-gone pair.
The other five are gaps or stale wording in help, docs, a doc comment and a warning message.
Each finding's text fixes its own correction, so all are marked mechanical.
