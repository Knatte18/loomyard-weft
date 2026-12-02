---
round: 1
ledger:
  - key: register-links-only-new-directories
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: failed-link-leaves-half-made-account-dir
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: run-args-refusal-no-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: registry-decode-error-unnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: register-accepts-non-directory-path
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: switchaccount-writes-default-usage-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: migration-registers-default-dir-link
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-hub-registers-doc-comments
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: retired-key-rows-derive-want-from-code-under-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-less-than-diff-breaks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: signal-ended-session-exit-code-minus-one
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eleven findings and no ledger key predates it.
The gating one is the half-made account directory a failed link leaves behind, which a retry then registers as is.
The register-links-only-new-directories finding is MEDIUM but `scope`, so it does not gate.
The rest are local corrections whose fix text fixes the result.
