---
round: 1
ledger:
  - key: unrun-record-cleared-by-calls-that-never-computed-it
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: review-unrun-tests-wiring-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: darn-guards-marker-requires-key-in-every-hub
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 opened three findings.

- The unrun-test record (gating): the naming of changed tests left unrun exists only on the narrow scope-own path of `internal/gatecli/scope.go`. Tree-scoped explicit targets, a high-risk match, a whole fold and a green-narrowed change list name fewer or none, and a pass then clears or shrinks the record. The proposed fix changes how the naming is derived, and leaves one helper unverified.
- No test pins that `reviewRubricNotes` fills the unrun-tests note from the verify directory's record.
- A test-only marker in `cmd/lym/testonlycode_linux_test.go` names `darn-guards`, which the shipped gate template does not declare. The author must choose between documenting the requirement and adding the key to the template.
