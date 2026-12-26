---
round: 1
ledger:
    - key: measurement-rule-dropped-by-labels
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: counter-declaration-texts-miss-empty-invocation-fact
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-rule-fragment-docs-out-of-date
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1:

- `measurement-rule-dropped-by-labels` (F1): the darn writer's prompt leaves out the gate-measurement rule based on labels and config, which cannot rule the case out.
  The finding asks for the rule to be rendered for every writer, which changes the approach.
- `counter-declaration-texts-miss-empty-invocation-fact` (F2): the langtable package doc and the language-table PATTERN background do not name the new counter fact.
- `test-rule-fragment-docs-out-of-date` (F3): the Go doc of `LoomFragmentLoosenedCheck` and the test-economy fragment's comment do not reflect the darn writer's conditional inclusion.
