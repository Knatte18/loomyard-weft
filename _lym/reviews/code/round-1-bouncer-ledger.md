---
round: 1
ledger:
  - key: python-way-forward-may-remake-same-system-venv
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gate-host-claim-overstates-when-line-prints
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pair-line-claims-every-tier-run-stays-local
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: printed-build-command-drops-dir-and-env
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cancelled-call-prints-unread-toolchain-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unread-toolchain-test-belongs-in-farmbar-table
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised its findings against the new unread-toolchain message: its way forward, its claims in docs and help text, the build line it prints, and its test.
The one gating item is the Python way forward, which need not yield a uv-managed CPython.
The review marks uv's fallback to a system CPython as unverified.
