---
round: 1
ledger:
    - key: rename-old-ahead-test-hand-written-scope
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: file-unit-rule-doc-resolved-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised two findings.

- F1 (`rename-old-ahead-test-hand-written-scope`): the no-head subtest of `TestCanonicalizeHandles_RenameOldAheadCreated` hand-writes a `planparser.AheadScope`.
  The review's fix text names the replacement, a parsed dependency fixture, so the fix is mechanical.
- F2 (`file-unit-rule-doc-resolved-wording`): the `fileUnitRuleApplies` doc says the Unit always comes from the RESOLVED old side.
  The review gives the replacement wording.
