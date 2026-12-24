---
round: 1
ledger:
  - key: kwinplace-doc-homes-paragraph-incomplete
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: setsparse-open-map-value-ignores-shapes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: finishrun-last-rung-only-after-verify-stop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: setvalues-unknown-wording-vs-shaped-keys
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: yamlengine-package-doc-operation-arguments
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed a comment-only diff.
Five corrected or neighbouring comments are still wrong or incomplete: one in `internal/kwinplace/doc.go`, one in `internal/weaverengine/run.go` and three in `internal/yamlengine`.
Each finding gives its replacement text and asks for no code change, so each fix is `mechanical`.
The review left one claim unsettled, about `internal/kwinplace/doc.go:52-53`; it is not a finding and has no ledger key.
It rejected one observation about help text in `internal/weavercli/reset.go`, a string literal outside the comment-only scope.
