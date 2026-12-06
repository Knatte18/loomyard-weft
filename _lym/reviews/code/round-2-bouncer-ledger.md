---
round: 2
ledger:
  - key: tierrun-file-length-ratchet
    rounds: [1]
    status: resolved
  - key: wiring-file-length-ratchet
    rounds: [1]
    status: resolved
  - key: parts-spec-handle-malformed-row-stale
    rounds: [1]
    status: resolved
  - key: hub-language-to-parts-check-untested
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: validate-parts-reloads-gate-config
    rounds: [1]
    status: resolved
  - key: testcheck-duplicate-go-row
    rounds: [1]
    status: resolved
---

Round 1 raised six findings; round 2 resolved five.
Both ratchet entries now match the files' line counts, the spec row matches `CheckExportName`,
validate-parts reads `c.env.HubLanguage` without reloading gate.yaml, and the duplicate `TestCheck` row is gone.

One finding remains: the hub language's path from gate.yaml through `wire`, the parts gate closure and `NewPartsGate`
is pinned by no test, because the new rows set `c.env.HubLanguage` by hand.
The fix text names the tests to extend, so it is mechanical.
