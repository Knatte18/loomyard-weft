---
round: 1
ledger:
  - key: github-routes-publish-unbudgeted
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: anthropic-url-source-blocks
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: credential-move-takes-slack-state
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: program-sender-claim-bypass
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: code-run-account-from-env
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: area-token-files-readable
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: receiver-rule-switch-and-launch-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: account-omitted-on-revival
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: namespace-read-unpinned-and-failure
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: token-migration-stale-old-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unmarked-process-github-reach
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: program-relayed-mail-channel
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: program-receiver-unjudged
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: acceptance-tiers-and-pattern-doc
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: support-log-contradicts-sender-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: alert-line-program-chosen-host
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised 16 findings, all open.
They cluster in four areas:

- **What a tent can still send out:** the GitHub routes, URL-sourced content blocks, the unmarked process's GitHub reach and the alert line's host name.
- **What a tent can still read, and the credential move:** the Slack state files, the area token files and the stale old-place token.
- **Creel's tented-sender and receiver rules:** program claims, the launch record, the namespace read, relayed mail, program receivers and the support-log contradiction.
- **The account a tented start passes:** code runs and revivals.

The remaining finding is on acceptance criteria: test tiers and the PATTERN background file.
