---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed second check inside configcli has no route to dobbyengine's cell check, so card 5 adds a `CheckResult` field to `configreg.Module` that the beam row sets to `dobbyengine.CheckAutonomyCells`, and `setChecked` and `writeHubWide` call it after `newLoadFailure`; `CheckWrite` is dropped, since its cell check would duplicate the hook."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer-report, plan round 1

## What changed

All edits are under `_lym/plan`. `lym loom validate-plan` answers `ok: true` after the last edit.

- F1: cards 3, 4, 5, 7, 8 and 13 list `cmd/lym#fileLengthRatchet` under **Edit** and carry a file-length paragraph for each ratchet-listed file they change.
  Card 13 puts `renderAutonomyPage`, `AutonomyPageFile` and the page's file-list helper in a new boardengine file, so `renderFiles` grows one line at most.
  Card 3 tightens its rewritten doc comments and, where that falls short, moves the escalation record's types and reader to another shedadapters file.
  Card 4 was added beyond the review's list: it edits `loomCLI.wire` in `wiring.go`, also ratchet-listed.
- F2: card 5 replaces `CheckWrite` with `CheckAutonomyCells`, adds the `configreg.Module.CheckResult` field, and has `setChecked` and `writeHubWide` run it after `newLoadFailure`, refusing and rolling back on any error.
  I read `writeHubWide` from line 450: a second check's error assigned to `err` takes the `rollBack` path, so the unverified point holds.
  A default-layer beam write from the prime reaches `writeHubWide`, so the seeded test row reaches the hook.
  The overview's Shared Decision names `CheckResult`.
  Card 5 also edits `configcli/doc.go` for the refusal over a stack already failing.
- F3: card 12's **After** adds 7 and 8; card 13's adds 5 and 7.
- F4: card 8's `TestModule_HoldsARoundTheTableHoldsAtFull` bullet passes the override reading to the `RoundHeld` call in the test's `HeldRound` closure, fakes `Deps.Level` with it, and updates the file comment.
- F5: card 8 edits `internal/loomcli/doc.go` and `internal/sheddriver/doc.go`; cards 3, 4 and 7 no longer list them under **Uses**.
- F6: card 15 names the two overview sentences and the rewording.
- F7: card 14 maps role-beams.md to `project-or-wide` (line 11) and `cancel` (line 90), with `end-review` kept only where a rule names a level.
- F8: card 5's set-autonomy text now places `KeyAutonomyCells` in a beam's or the prime's beam.yaml only.
- F9: card 8 drops the `TestCirclingVerb_Records` row and edit target, and names card 10's tier1 step as the test of that accept.
- F10: the overview counts card 8 as under 0.15 seconds and the sum as about 1.4.

No test was added or changed in code, so there is no red-check; the round changes plan text only.

## Self-check

- fix-consistency, LOW: card 4 lacks the ratchet target. Fixed.
- fix-consistency, LOW: `configcli/doc.go` "refused only on a new failure" sentence. Fixed: card 5 edits `configcli/doc.go`.
- fix-claims, LOW: card 5's `--unset` passes claim was unconditional. Fixed: it holds once no layer holds a disallowed entry.
- fix-proposal, LOW: card 3's doc-comment offset may not cover the added fields. Fixed: card 3 names a second offset.
- fix-affected-set, MEDIUM: card 4 lacks the ratchet target. Fixed, a duplicate of the first finding.

All four forks returned reports.

## Disputed

None.

## Deferred

None.

## Rulings

None.
