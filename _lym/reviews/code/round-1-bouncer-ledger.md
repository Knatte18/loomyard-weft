---
round: 1
ledger:
  - key: detach-e-domain-unmeasured
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: missing-path-row-tests-helper
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-diff-list-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-lym-code-claim-vs-test-edits
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-sh-repo-from-cwd
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: toolchain-grant-list-short
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: abi11-bit-claim-too-wide
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: index-link-text-target
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings: two `design` at MEDIUM, five `consistency` at LOW and one NIT.
The two design findings are both report claims that outrun what the trials measured (F1, F2); their fixes are spelled out as text edits.
The rest are wording or script-header mismatches with the diff.
