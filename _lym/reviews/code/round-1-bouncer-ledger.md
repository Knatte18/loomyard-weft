---
round: 1
ledger:
    - key: mismatch-created-own-language-path
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: self-glyph-read-in-plan-language-only
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: dotted-unit-taken-for-source-file
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: resign-arrow-one-reading
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: none-tier-lifts-script-guard
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: hubsetupneeds-untested-over-rows
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: python-refusal-texts-old-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: run-limits-stencil-one-language
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unreadable-ref-error-language
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: mismatch-names-first-language-only
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-single-language-passages
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-single-language-reads
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-plan-language-parses-glyph
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened 13 keys, one per finding, in the review's order (F1 to F13).

The gating cluster is how plan refs are read when a plan spans several languages: the language-mismatch check, self glyphs, dotted units ending in a source extension, and re-sign arrows.

One open choice concerns the foreign-script guard when a tier's scoper is `none`: keep the lifted guard, or keep the guard for a hub whose `gate.scoper` row lists source extensions. Several text findings (refusal, stencil, overview) depend on that rule.

The rest are a missing test over the table's rows for the machine setup report, and stale or imprecise messages, docs and comments.
