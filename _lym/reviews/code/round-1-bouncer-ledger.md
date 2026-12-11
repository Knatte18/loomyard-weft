---
round: 1
ledger:
  - key: dependency-read-not-path-signal
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farmdoc-stale-carried-toolchains
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gate-farm-doc-stale-carried-toolchains
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 is the first round, so there is no prior ledger.

- `dependency-read-not-path-signal` (F1): `farmPrograms` treats a language as carried when the farm request carried its dependencies.
  The run's PATH, however, comes from the listener's `Provision.Extras` through `RunRequest.ExtraToolchains`.
  This leaves two wrong cases: a readable lock with no provisioned node still fails, and a missing lock hides a lost toolchain.
  The Goal's Idea prescribes this signal, so the class is `decision` and the choice belongs to the parent.
  Replacing the signal would change the approach, so the fix is `design-wrong`.
- `farmdoc-stale-carried-toolchains` (F2): the package doc at `internal/gatecli/farmdoc.go:226` needs a "whose dependencies the farm request carried" qualifier.
- `gate-farm-doc-stale-carried-toolchains` (F3): the user doc at `docs/gate-farm.md:310` needs the matching qualifier.

No finding is gating, so the verdict is CONVERGED.
