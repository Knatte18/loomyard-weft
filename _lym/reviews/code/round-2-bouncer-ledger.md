---
round: 2
ledger:
  - key: unrun-record-cleared-by-calls-that-never-computed-it
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: review-unrun-tests-wiring-untested
    rounds: [1]
    status: resolved
  - key: darn-guards-marker-requires-key-in-every-hub
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened three findings. Round 2 narrowed them.

- The unrun-test record: the code now reads the change from the parent merge base on every scope-own path. What remains is wording in `internal/gatecli/doc.go`, `internal/gateslot/template.yaml` and the change description, which the review gives as exact replacements. It is LOW and mechanical.
- The wiring test for `reviewRubricNotes` now exists, and it is resolved.
- The darn-guards marker: the arbiter's ruling keeps the marker, and the sentence it requires in `pattern/PATTERN-test-only-code.md` is still missing. It is LOW and mechanical.
