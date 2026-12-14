---
round: 1
ledger:
  - key: overview-says-setup-installs-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: recheck-failure-drops-install-outcome
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, neither gating.

- `overview-says-setup-installs-nothing` (F1): `docs/overview.md` still says `lym machine setup` installs nothing. The finding gives the replacement wording.
- `recheck-failure-drops-install-outcome` (F2): when the re-check after the installs fails, `Setup` returns an empty result and `runSetup` prints only the error. The finding gives the change in `internal/machinesetup/install.go` and `internal/machinecli/setup.go`, and notes that no test reaches that error today.
