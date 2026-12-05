---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed BoardParent field, and added to it: an event whose beam is a project the board holds as done stays in that beam's scope. The proposed fallback to the next open beam would mail the beam's already reported events again from the prime, whose mark never held them. Read for the unverified point: boardengine.ParentBeam skips done projects, and Store.Prune keeps a done project while a surviving entry names it."
  - id: F2
    disposition: fixed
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
---

# Fixer report, code round 1

## Changes

- F1: `TaskView.BoardParent` is filled for every entry in `battencli.DobbyTasks`, and the report flush scopes by it.
  An event of a done beam stays with that beam (see the disposition).
- F2: the parked resume-cap notice is recorded as a run notice, batched or woken; the gate-hold notice is recorded as a run notice that wakes.
  The every-run-event claim is narrowed in `docs/overview.md`, `internal/dobbyengine/doc.go` and the change description.
- F3: `beam.orch_wake_batched` and `beam.report_batch_min` joined `unnamedBeamKeys` in Finalize's config-change notice.
- F4: three rows added to `TestReportFlush_LandingDelivery`: a failed append, a run ended without landing, a Sketch line.
- F5: a Sketch line is class `hand-back`, and `LandNoticeState.Sketch` is gone.
- F6: a memory with no class records no class.
- F7: a `beam.yaml` that does not load is logged once per episode by the flush.
- F8: `PATTERN-hub-events` says the append returns its error.
- F9: the change description's blast radius is `hub`; `lym loom validate-description` passes.

Commits: F3 and F8 each alone, F1, F2, F4, F5, F6 and F7 together, then three commits for the self-check's findings.
The gate over `dobbyengine`, `battencli`, `landingshed` and `hubevents` passed after the last edits; comment lint passes.

## Red checks

Each ran in tier0 with the covered code broken, failed, and was restored to a clean tree.

- `TestReportFlush_AtFullTheDefaultKeysBatchIntoOneMailPerInterval`: with the scope reading `Parent`, the `beam-x` run's event was mailed.
  With the done-beam condition removed, the done beam's event was mailed.
- `TestDobbyTasks_ReadsDependenciesAndParent`: without the `ParentBeam` call, the beam member read `main`.
- `ABatchedLandingWhoseAppendFailsPostsAtOnce`: with `batchEvent` ignoring the append's error, no notice was posted.
- `ARunEndedWithoutLandingPostsAtOnce`: with `landNoticeClass` always `landing`, the lines were batched.
- `AMotifRunsSketchLinePostsAtOnce`: with the Sketch line classed `landing`, the lines were batched.

## Self-check

- fix-code-correctness, BLOCKING (a done beam's events mailed again by the prime): fixed differently from either option it implies, by the done-beam scope rule under F1.
- fix-proposal, BLOCKING, done-beam trigger (same finding): fixed differently, as above.
  Counting done beams in `BoardParent` was not done: an entry filed under a done beam is driven from above it, so its events would reach no flushing dobby.
- fix-proposal, same finding, moved-entry trigger: deferred, see below.
- fix-consistency 1, LOW (run-notice docs leave out the gate hold): fixed.
- fix-consistency 2, LOW (`ClassLanding` and `ClassHandBack` docs on the Sketch line): fixed.
- fix-consistency 3, LOW (`template.yaml` and the batched-report doc on the gate-hold notice): fixed.
- fix-consistency 4, LOW (`ParkState.CapNoticed` doc and recovery log): fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

- Self-check, fix-proposal, moved-entry trigger: moving an entry to another project while its batched events are still in the record lists them again in the new board parent's report, since each worktree's mark is its own.
  The decision record requires the scope to be looked up on the board by the event's slug.
  Closing it needs a parent decision: accept the repeat, or scope by the event's recorded beam in place of the board lookup.
- Known limit of the done-beam rule: events a beam's dobby had not yet flushed when the beam landed and was torn down are mailed by no dobby; they stay in the event record.
  Mailing them from another dobby needs a shared record of what was mailed, which the decision record's never-tracked mark does not give.

## Rulings
