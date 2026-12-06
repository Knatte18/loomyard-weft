---
round: 2
ledger:
  - key: setup-screen-still-driver-bounded-transient
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: malformed-claude-json-no-way-forward
    rounds: [1]
    status: resolved
  - key: resolve-account-refusal-skips-area-login-step
    rounds: [1]
    status: resolved
  - key: setup-classification-fatal-on-needle-alone
    rounds: [1]
    status: resolved
  - key: zsh-fish-wrappers-read-startup-file
    rounds: [1]
    status: resolved
  - key: seeded-config-dir-world-readable
    rounds: [1]
    status: resolved
  - key: setup-way-forward-test-repins-area-step
    rounds: [1]
    status: resolved
---

Round 1 raised seven findings; round 2 resolves six and carries one.
The open finding is that a setup-screen start still reaches the shed driver as a transient agent start.
`Class` in `shedtransient` checks the fixer-fork error and any existing transient mark before its setup-screen case,
so a gate fixer start failure is relaunched.
A writer seat's start failure loses its setup-screen cause in `seatengine`, and `writerExit` rebuilds it as plain `ErrNotStarted`.
The chair, burler and landingshed paths no longer relaunch.
