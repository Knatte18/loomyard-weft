---
round: 1
ledger:
  - key: setup-screen-still-driver-bounded-transient
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: malformed-claude-json-no-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: resolve-account-refusal-skips-area-login-step
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: setup-classification-fatal-on-needle-alone
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: zsh-fish-wrappers-read-startup-file
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: seeded-config-dir-world-readable
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: setup-way-forward-test-repins-area-step
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, one gating.
The MEDIUM design finding is that a setup-screen start is relaunched by the shed driver as a transient agent start.
The rest are LOW or NIT: a malformed `.claude.json` refusal with no way forward, a refusal that skips the area login step,
a setup classification resting on a heading alone, zsh and fish wrappers that still read a startup file,
a world-readable seeded directory and a re-pinned test row.
