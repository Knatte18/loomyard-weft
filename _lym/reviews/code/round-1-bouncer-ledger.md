---
round: 1
ledger:
  - key: failed-digest-after-pass-drops-applied-renames
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: template-renames-field-description-omits-earlier-attempts
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: waiting-digest-renames-exclusion-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: earlier-renames-state-round-trip-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened four findings.
The gating one is that an attempt failed for an unrendered amendment, after the post-batch pass applied its renames,
persists a failed digest without them, so later recoveries omit them.
Its fix changes the stated rule that a failed digest lists no renames.
The others are a template field description that disagrees with the same template's recovery wording,
and two missing tests: the waiting-digest exclusion and the persistence of `EarlierRenames`.
