---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- F1, fixed as proposed, in `_lym/discussion/decision-record.md`:
  - D4's start bullet says the attempt-directory copy is made by D2's `internal/friction` copy function, called from the dobby step once per slug, from the slug's run subdirectory in the hub directory into the attempt directory's run subdirectory, with a temp name and then a rename.
  - The Constraints' `PATTERN-run-records` bullet names the function as the writer of the hub directory's copies and of the dobby's attempt-directory copies.
  - A new Constraints bullet, `PATTERN-leaf-packages`, names `internal/friction`'s closed import set (`internal/friction/leaf_enforcement_test.go`) and keeps the hub friction lock in the callers, `battenshed`'s `Land` and the dobby step.
    D2 gains the same point in one sentence.
  - Premise checked: `internal/friction/leaf_enforcement_test.go:17-21` allows only `internal/logger`, `internal/stencil` and `internal/stencilstore`.
- `_lym/discussion/support-log.md` gains a Round 2 entry.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, LOW: D2 tied the copy function to the hub directory, and D4 did not say what the dobby passes for the skip list and callback. Fixed: D2 says the caller names the source and destination run subdirectory, and D4 says the dobby passes no names to skip and no callback.
- fix-consistency, fix-proposal and fix-way-forward (merged), LOW: the lock wording said both callers poll, though the dobby takes the lock without waiting. Fixed: D2 and the Constraints bullet say only `Land` polls.
- fix-claims: no findings.
- fix-way-forward, note outside its lens: a copy failing partway through the dobby step has no stated outcome. Not a finding: the gap predates this round's change, and the rubric puts untouched text out of scope.

## Disputed

None.

## Deferred

None.

## Rulings

None.
