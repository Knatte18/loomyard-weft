---
round: 1
ledger:
  - key: deny-body-rule-deleted-while-guard-ships
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: errnotentroute-way-forward-dead-end
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-executable-write-fix-unaccounted
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: change-description-false-claims
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tenting-package-comment-describes-removed-code
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: github-route-clause-without-policy-or-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docslink-allowlist-comment-contradicts-entry
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review finds the removal the board entry asks for is made.
What is open is text the cut left wrong and a change description that does not match the branch.
Two design findings at MEDIUM gate the loop: the deleted `deny_body` rule and the `ErrNoTentRoute` way forward.
