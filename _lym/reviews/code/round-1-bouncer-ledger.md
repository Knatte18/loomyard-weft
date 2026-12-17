---
round: 1
ledger:
    - key: test-economy-rule-copies-outside-fragment
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: research-study-preamble-index-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: discussion-lens-review-loses-test-rule
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: fragment-reach-claims-do-not-hold
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 is the first round. The change moves the test-economy rule into the shipped fragment `loom-fragment-test-economy`, and the four findings are all about how completely that landed.

- Copies of the rule remain in the refusal spec, the fix-check and harden rubrics and the embedded lens texts.
- The research study the change acts on, and its index entry, still say nothing has acted on it.
- The Discussion-Write writer reads its rubric unfilled and does not include the fragment, so it gets neither the rule nor a resolvable path. This changes how the rule is delivered, hence `design-wrong`.
- Three sites claim every brief and rubric reaches the fragment, which is not true of several implementer and fixer briefs.
