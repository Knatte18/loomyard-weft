---
round: 1
ledger:
  - key: stalehub-doc-claims-every-test-copies-it
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fold-decline-reason-omits-shared-setup
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW consistency findings and nothing gating.

- `stalehub-doc-claims-every-test-copies-it` (F1): the doc comment in `internal/hubreconcile/ensure_integration_test.go` says every test of the package copies the hub, which the tier0 tests do not. The finding gives the replacement line.
- `fold-decline-reason-omits-shared-setup` (F2): the first Design decisions bullet of `_lym/landing/summary.md` leaves the per-test setup a fold could share out of the saving it states. The finding asks for a corrected sentence and keeping the conclusion only if it still holds.
