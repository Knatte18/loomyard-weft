---
round: 1
ledger:
  - key: codex-sessions-no-web-hook
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: hook-input-fields-unconfirmed
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: replay-web-log-only-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: settings-web-hook-test-redundant
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: open-launch-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: missing-tool-input-empty-target
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, F1 to F7, in that order of the keys above.
F1 is the one design question: whether and how a Codex session gets the web hook.
The rest are local corrections.
