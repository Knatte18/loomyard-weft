---
round: 1
ledger:
  - key: died-api-error-envelope-fact-missing-from-help
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: run-verb-behaviour-in-cli-go-header
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: header-misstates-skill-retry
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: focus-flag-test-name-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four consistency findings and no design finding. The most serious is F1 (MEDIUM): the died/api-error envelope sentence was cut from the `run` Long help and survives only in the `cli.go` header. F2 and F3 both concern that header (misplaced `run` behaviour, and a wrong claim about which skills are retried). F4 asks for a rename of the focus-flag test. All four have fixes that the review text already fixes.
