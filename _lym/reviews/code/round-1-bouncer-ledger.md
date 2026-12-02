---
round: 1
ledger:
  - key: build-skew-class-lags-config
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gatecli-wirings-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: skew-refusal-names-config-fix
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kept-limits-warning-repeats
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gateslots-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unjudged-kinds-lists-omit-config-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reflection-stencil-build-skew-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-gate-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, all open.
The two MEDIUM `design` findings gate: the build-skew class reads a stamp written only after the whole walk,
and no test pins the two gatecli wirings of the fix.
The six LOW findings cover a double way forward in a skew refusal, a repeating fallback warning, and four stale docs or descriptions.
