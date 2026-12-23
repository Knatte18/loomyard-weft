---
round: 1
ledger:
  - key: unlisted-joiner-half-rewrite
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: singular-card-to-count-read-as-range
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lone-number-in-non-card-column-silent
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: block-marker-table-and-wrap-misread
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: underscore-emphasis-number-hidden
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card-column-pattern-wider-than-docs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card-index-intent-reference-unreported
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: prosemention-doc-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings, all open.

The two gating ones are both in the number-list matching at `internal/planparser/renumber.go:704`.
One is that joiners the pattern lacks leave a reference half rewritten with no report.
The other is that `to` and `through` after a singular `card` take a following count as a card, which also raises false dependency findings.

The open scope finding on lone numbers under non-card columns asks to change a documented design decision.

The rest are smaller: tables and wraps behind block markers, underscore emphasis, a card column pattern wider than its documentation, unreported Card Index intent references, and a stale doc comment.
