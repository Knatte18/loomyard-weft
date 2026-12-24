---
round: 1
ledger:
    - key: transcript-stand-ins-hand-written
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: operator-step-halt-without-handback-untold
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: sampler-session-wait-no-note
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: slack-message-keeps-undecided-prompt
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: halt-chase-min-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: upgrade-notice-claims-slack
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: held-run-keeps-left-halt-post
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: undecided-settled-before-pane-check
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: action-note-slug-recorded-after-filing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: down-orch-post-wrong-time
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: posting-rule-comments-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
## Round 1

Eleven findings: one BLOCKING, four MEDIUM, six LOW. All are open.

The gating ones are the hand-written transcript entries in the new tests, the operator-step halt that no channel carries when the relay does not take up its hand-back, and the Slack message that an earlier undecided prompt overrides.
The other two MEDIUM findings are the missing user note for a run waiting at `Sampler-Session` and the stale `halt_chase_min` comment.
