---
round: 1
ledger:
  - key: missing-shortname-refusal-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fixedstrandname-departure-unrecorded
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ratchet-test-unrun-not-listed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all still open.

- `missing-shortname-refusal-untested` (F1, gating): the `TestStart_Refusals` row in `internal/orchcli/start_test.go` now asserts only its own stub's text, and no test reaches the real refusal in `orchroute.FixedStrandName`.
- `fixedstrandname-departure-unrecorded` (F2): `_lym/landing/summary.md` does not say why the diff calls `FixedStrandName` where the board entry's Idea names `StrandOf`.
- `ratchet-test-unrun-not-listed` (F3): the summary does not list the edited ratchet test as unrun.
