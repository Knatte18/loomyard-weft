---
round: 1
ledger:
  - key: confined-launch-records-standin-digest-as-held-login
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: overview-still-starts-login-under-tenter
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: change-description-door-should-be-one-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: confined-flag-and-tenter-wrap-read-switch-twice
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pattern-tent-git-writes-names-login-under-tenter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: prepare-openlaunch-comments-claim-real-credentials-guarded
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: loginreplaced-describes-readonly-login-file-present-tense
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-lym-files-lacks-claude-tent-directory
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger): eight findings, all open.
The gating one is F1, a design flaw in which a confined launch records the stand-in token's digest as the held login. RenewLogin's refused-again check then never fires for a confined run, and a provider-refused real token restarts the session in a loop.
F4 is a lower-severity design finding about reading the tenting switch twice per launch.
The rest are documentation, comment and change-description consistency fixes left behind by moving `lym claude login` outside tenter and adding the claude-tent directory.
