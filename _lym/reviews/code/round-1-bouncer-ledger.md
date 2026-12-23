---
round: 1
ledger:
  - key: beam-start-value-change-reach-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: writenewbeamsettings-docstring-too-long
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two findings, both consistency.

- `beam-start-value-change-reach-undocumented` (F1): `contracts/orchrole/role-beams.md` and `README.md` do not say that a changed `beam.pull_request` on a beam misses tasks already started, or that their forked value beats a grouping project's `run_settings`. The finding gives the text to add and asks for no code change. It marks one point unverified: that a task's own `run_settings` reach its local config file rests on `docs/overview.md`.
- `writenewbeamsettings-docstring-too-long` (F2): the docstring in `internal/loomcli/pawlwiring.go` is over the length limit. The finding gives the replacement text.
