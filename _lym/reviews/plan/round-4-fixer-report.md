---
dispositions:
  - id: F10
    disposition: fixed
---

# Fixer report, plan review round 4

## Changes

- F10, `_lym/plan/03-operator-refusals.md`, Tests:
  both missing-layer rows now inject an opaque error that holds no tenter wording.
  Each wants that error passed on, its own text and the operator-approval mark.
  The hand-written tenter lines and the way-forward assertions are gone.
- Outside the findings, `_lym/plan/04-tent-settings.md`, Tests:
  `TestForAgent`'s `gate` column and `SwitchOnRunsUnderTheHubsOnePolicy` now write the gate config through `configengine.Set`,
  as the record's entry "Card 4's tests write the gate config through configengine.Set" decides.
  The review describes this edit but leaves it out of `findings`, so it has no disposition above.

No test was added or changed in the repository, so no red-check ran.
The review's note that a fixed F10 row would still fail on broken code stays unverified until the rows exist.
`lym loom validate-plan` passed.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal, LOW: card 3's two missing-layer rows duplicate each other and overlap `ARefusedStartStartsNoSession` — deferred.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- Self-check, fix-proposal LOW.
  Card 3's rows `ARequiredLayerMissingStartsNoSession` and `ALayerMissingSinceTheApprovalStartsNoSession` now have the same input and wants,
  and no planned test reaches `tenting.RequiredLayerMissing` or the two new branches of `refusedStart`.
  The record's entry "Card 3's missing-layer rows inject an opaque error, not tenter's text" names both rows.
  Closing this needs the parent to record that one row is dropped.

## Handed to the parent

None.

## Rulings

None.
