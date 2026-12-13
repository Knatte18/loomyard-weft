---
round: 1
ledger:
    - key: relaunch-overwrites-guarded-links-before-repair
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: new-link-tests-skip-on-windows
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: stop-verb-runners-send-no-repair-mail
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: finalize-early-returns-skip-repair
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: account-own-file-passes-tented-start
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: repair-runs-while-kept-session-alive
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: opened-and-revived-sessions-not-guarded
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: untented-launch-fails-on-shared-entry-read-error
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: repair-failure-line-wrong-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: notifier-docs-omit-repair-notice
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: launchwithtenter-doc-omits-link-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: docgo-link-paragraph-splits-guard-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.
The main theme is that the repair after a tented session does not run on every way such a session ends: relaunch, re-prompt, early returns from `finalize`, kept strands and opened sessions.
The second theme is reach: some runners send no mail, a revived strand gets no start check, and an account's own `CLAUDE.md` passes the start check.
The rest are a test-placement rule violation and documentation or message wording.
