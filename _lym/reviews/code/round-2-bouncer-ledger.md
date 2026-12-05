---
round: 2
ledger:
  - key: local-acquire-failure-prints-second-json
    rounds: [1]
    status: resolved
  - key: drain-refusal-names-only-handshake-version
    rounds: [1]
    status: resolved
  - key: gate-farm-doc-new-slot-count-waits-for-next-start
    rounds: [1]
    status: resolved
  - key: no-test-pins-unnamed-slot-count-joins
    rounds: [1]
    status: resolved
  - key: summary-slot-count-decision-contradicts-code
    rounds: [1]
    status: resolved
  - key: merge-door-two-way-over-wire-format-change
    rounds: [1]
    status: resolved
  - key: voided-rerun-after-farm-refusal-files-budget-finding
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: refused-local-build-reported-as-failed-build
    rounds: [1]
    status: resolved
  - key: lymfarm-package-doc-names-only-version-drain
    rounds: [1]
    status: resolved
  - key: gate-farm-doc-omits-local-budget-rerun
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings; round 2 confirmed nine fixed.

The one survivor is the voided budget re-run after a farm refusal.
The parent ruled it in scope, and the code still files the unconfirmed farm time as a budget finding when the re-run can run on neither machine.
Round 2 reraised it as F1 at LOW, class `design`.
Its fix adds a field on `measurement`, a notice kind and a test row, so it changes an interface and is `design-wrong`.
