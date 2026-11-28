---
round: 1
ledger:
  - key: marked-narrowed-call-silent-override-and-drop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: darn-fragment-hardcodes-go-run-filter
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: marked-target-spellings-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: way-forward-run-filter-unanchored
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: marked-refusal-misstates-unaccepted-spelling
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gatecli-doc-scope-form-stale-for-marked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: marked-narrowed-listing-failure-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: timeout-cap-boundary-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-omits-timeout-min-meaning-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: suspend-cap-test-hangs-on-failure
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opened every key; none recurs.
The gating keys are `marked-narrowed-call-silent-override-and-drop` and `marked-target-spellings-untested`.
Most findings sit around the narrowed marked call: its output, its target matching, its refusal wording, its docs and its test rows.
The rest concern the suspend-excluding timeout's tests and the change description's merge-danger call.
