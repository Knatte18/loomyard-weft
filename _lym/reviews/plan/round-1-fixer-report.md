---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "isConditionReason moves to steprules.go unconditionally and is an Edit target, not only when the judgement's lines fall short, so the card's target list is definite."
  - id: F6
    disposition: fixed-differently
    reason: "Card 3 holds drive.go at exactly 1035 lines and drops its fileLengthRatchet target, since the change is line for line and an at-or-under bound left a named target that is normally never edited. Card 35 is bound to the entry as card 33 leaves it, not to 2272, since card 33 may lower it."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Plan-review fixer report, round 1

## Changes

All changes are in `_lym/plan`.

- F1: card 36's `decideHalf` answers the later attempt's and the resume probe's fork-count mismatch, leaves the other errors to the callers, and `TestDecideHalf` has a row for each new arm.
- F2: card 28 re-signs `redFirstGate.verify`, adds `redFirstGate.final` to its targets and states how `final` treats a hold.
- F3: card 28's `TestDecideRedFirstRun` rows now agree with the exit-5 rule.
- F4: card 34 stages `settleDecisionContinue` as `decideDecisionContinue` with its own table, including the next round's focus on the continue step.
  Card 38 no longer keeps `TestBouncer_DecisionEscalation` for those branches.
  The overview drops the inline exemption, takes card 34 off that decision's card list, raises shedadapters to +14 and card 34's budget to 0.3 seconds.
- F5 (fixed differently): card 18 bounds `loop.go` at 1000 lines and moves `isConditionReason` to `steprules.go`.
- F6 (fixed differently): card 3 keeps `drive.go`'s line count; cards 33 and 35 bound `bouncer.go` by its ratchet entry.
  The overview's ratchet decision states the same.
- F7: card 21 moves the second-waiter subtest into `TestWaiterFlow` as two named rows; card 23 and the Card Index line say "rows".
- F8: card 28 names `internal/loomshed/redfirstrules_test.go`.
- F9: card 18 keeps the nil `LeavesToDriver` reading.
- F10: card 11 leaves `reroute.go`'s file comment alone.

No test code changed, so no red check applies.
`lym loom validate-plan` answered `ok: true` after the last edit, with informational findings only in the run before the self-check fixes.
A second run started to list the findings of the final state was stopped, so those findings were not read again.

## Self-check

- fix-consistency, MEDIUM (card 3's ratchet target has nothing to change): fixed, merged with the two findings below on the same target.
- fix-consistency, LOW (card 28's row list drops the "any other code" case): fixed.
- fix-consistency, LOW (Card Index line 21 says "case"): fixed.
- fix-claims, LOW (card 18 gives an inaccurate reason for moving `isConditionReason`): fixed.
- fix-proposal, LOW (card 3's ratchet target): fixed, merged as above.
- fix-affected-set, LOW (ratchet targets and the overview's ratchet decision): fixed differently.
  Card 3's target is dropped and the overview states the bound.
  Cards 33 and 35 keep their targets, since their moved doc comments are expected to shrink `bouncer.go`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
