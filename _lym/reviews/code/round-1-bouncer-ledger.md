---
round: 1
ledger:
    - key: critical-definition-covers-every-refusal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: rubric-critical-case-finding-not-capped
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: plan-review-upstream-rejected-rule-misread
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: harden-rubric-lacks-merge-or-drop
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: redundant-test-exactly-as-missing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: raw-io-exemption-unnamed
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first review of a text-only change to the test-economy patterns, the rubrics and the refusal spec.
The one gating finding is the definition of critical: its "lets a refused step through" clause makes every refusal critical, so the per-refusal test rule returns.
The other findings are wording conflicts between the rubrics and the patterns: a missing severity cap, a reordered sentence that reads as no finding, a missing sentence in the hardener rubric, a stale "exactly as a missing one is", and a dangling exemption.
Each fix is a local edit the review text already fixes.
