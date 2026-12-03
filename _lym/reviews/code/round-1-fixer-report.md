---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F2 (`029641f1a`): `CatchUp` lists a run that is owned elsewhere and detached in `Detached` only, and calls no `HandOver`.
  The `CatchUpRun.Detached`, `CatchUpReport.Detached` and `CatchUp` doc comments and `doc.go`'s catch-up bullet say the hand-over waits too.
  `reportDetached`'s log line and notice cover both a waiting push and a waiting hand-over, and `catchUpSucceeded` drops the per-run memory of `Detached` runs.
  Red check: with the new case removed, `TestCatchUp/ARunOwnedElsewhereWithADetachedCodeWorktreeIsReportedAndNotHandedOver` failed,
  showing the `handover away-detached m2` call and the slug in `HandedOver`.
- F3 (`935b711bf`): added `fabricengine.ReadHeadDetached`, which reads the head and the detach marker with no file status, and `readRunForCatchUp` calls it.
  No test changed.
- Self-check (`a6919b0fc`): a beam dobby's `handOver` reports the runs its catch-up left detached.
  While a hand-over waits, it ends no subject, archives nothing, stays up and retries at the next probe tick.
  The notice names `lym batten run <slug>` as the step that hands over a run another machine owns, and the doc comments and `doc.go` agree.
  Red check: with the waiting branch disabled, `TestRun_ForeignOwner/ADetachedRunKeepsTheDobbyUpUntilItsHandOverGoes` failed,
  with one catch-up in place of three and the dobby's stop line logged.

- Comment wrap repair: two comments in `internal/dobbyengine/catchup.go`, on `CatchUpRun.Detached` and `CatchUp`,
  broke a sentence across lines and now put one sentence on each line.
  Comment text only.

Gate: tiers 0 and 1 with the guard tests passed on `internal/dobbyengine`, `internal/battencli` and `internal/fabricengine` after F2 and F3,
and again on `internal/dobbyengine` after the self-check changes and after the comment wrap repair.

## Self-check

- fix-code-correctness, MEDIUM, the beam dobby exits past a detached run with no notice: fixed.
- fix-code-correctness, MEDIUM, checking the branch out triggers no hand-over: fixed, by naming the step in the notice and the docs.
  A dobby outside a beam's own hand-over still owes no catch-up for the checkout.
- fix-consistency, MEDIUM, the hand-over and adopt catch-ups discard `Detached`: fixed for the hand-over.
  The adopt's catch-up still discards the report; the notice is the dobby's, from its own catch-up.
- fix-consistency, LOW, `handOver` and `doc.go` loop bullet stale: fixed.
- fix-consistency, LOW, the `OwnedHere` comment: fixed.
- fix-consistency, LOW, the checkout owes no catch-up while the docs implied it: fixed, in the notice, `doc.go` and `oweHandOverCatchUp`'s comment.
- fix-proposal, MEDIUM, a skipped hand-over has no trigger after the checkout: fixed as in the line above.
  Its tail, that a run with a takeover entry keeps its processes running: disputed, every fix worse.
  Calling `HandOver` for a detached run fails once the pair has an owed transition tip, since `internal/fabricengine/handover.go:216` reads the current branch,
  and `internal/gitrepo/gitrepo.go:352` refuses a detached HEAD.
- fix-proposal, MEDIUM, the beam dobby exits with the run not handed over: fixed.
- fix-affected-set, MEDIUM, the beam dobby drops `Detached`: fixed.
- fix-affected-set, LOW, stale general statements: fixed in `handover.go` and `doc.go`.
  For `internal/hibernateengine/wake.go:100` and `internal/battenshed/innerrun_owner.go:114`: disputed, every fix worse.
  Both state the general rule in passing, and repeating the detached exception there duplicates `internal/dobbyengine/doc.go`'s catch-up section.

## Disputed

None.

## Deferred

None.

## Rulings

None.
