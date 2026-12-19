---
dispositions:
  - id: F2
    disposition: fixed
---

# Round 2 fixer-report — discussion

F1 is `decision`-class and sits with the parent, so this report leaves it out.

## Changes

- F2 (fixed as proposed), `_lym/discussion/decision-record.md`:
  - D2: deleted the `lymnet/farmserve` bullet `the own-user mode's check of the machine's needs.`, and the probe bullet now ends the list.
    D2's acceptance criterion says "each family D2 names as moving" and lists no families, so it already matches the shorter list and needed no edit.
  - D4, `lymnet/farmserve` tier1 paragraph: added that `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one case through the real mode, citing `pattern/PATTERN-gate-farm.md`, for the refusal of a machine that cannot start a runner.
    Its other cases fold into that case or go, because `ownUserNeeds` and `ownUserRefusal` in `lymnet/farmserve/ownuser.go` are already pure.
  - Checked before editing: `lymnet/farmserve/ownuser.go:85-97` shows both functions only wrap a cause, and the call sites at `lymnet/farmserve/ownuser_linux.go:66,86,92` wrap an effect's error.
    `pattern/PATTERN-gate-farm.md:35-36` cites the test for one clause only.
- Self-check follow-ups, same file, D4:
  - The new sentence now names `pattern/PATTERN-gate-farm.md` instead of "the same background", which pointed at the release background.
  - The sentence that sends the own-user tests' decision cases to D2 rows now also excepts the own-user refusal cases.

No test was added or changed, so nothing needed a red-check.

## Self-check

- fix-consistency, MEDIUM, the "(the same background)" phrase names the wrong background: fixed.
  The fix-claims MEDIUM on the same text was merged into this one.
- fix-consistency, LOW, the "bar the cited cases below" sentence still sends the own-user refusal cases to D2 rows: fixed by widening that sentence's exception.
  The fix-proposal LOW 1 on the same text was merged into this one.
- fix-proposal, item 2: the fork did not raise it as a finding.
  It notes that D5's critical-case rule already covers the `NoUIDMapPackage` case, so nothing needed doing.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
