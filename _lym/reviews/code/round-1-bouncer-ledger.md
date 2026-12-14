---
round: 1
ledger:
  - key: github-auth-tests-clause-exceeds-guard
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: ended-review-check-passes-on-empty-inbox
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stand-in-inventory-deletes-prkit-record-seed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger): the review approved the diff and raised three findings, none gating.

- `github-auth-tests-clause-exceeds-guard` (F1): `pattern/PATTERN-github-auth.md:22` extends the import rule to tests, but the guard in `cmd/lym/ghguard_test.go` walks production files only.
  The finding's main fix adds a sentence saying review holds tests to the rule; it offers a guard change as an unverified alternative.
- `ended-review-check-passes-on-empty-inbox` (F2): the check at `internal/viewcli/hubs_test.go:156` asserts only that pull request #7 is absent.
- `stand-in-inventory-deletes-prkit-record-seed` (F3): `docs/research/no-fake-other-modules/loom-landing.md:187` still marks all of `prkit` as going away.
