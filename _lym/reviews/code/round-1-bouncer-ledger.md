---
round: 1
ledger:
  - key: cliwire-doc-only-geometry-constructors
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: cwd-resolution-engines-resolve-no-cwd
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: geometry-builder-list-omits-reed-endsession
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: fabric-core-narrow-test-exceptions-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: single-repo-hub-board-push-branch-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-isolation-kit-assertion-list-incomplete
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: config-layers-hubreconcile-read-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all about wording; the review reports the code changes as sound.
Six concern text that claims more completeness than the code holds: lists and exception clauses in `pattern/` that miss a site, or say "one" where there are more.
The seventh is a package doc in `internal/cliwire` that still states the old constructor rule.
The `cwd-resolution` engine sentence is carried as `design` because the new text is false against the code.
