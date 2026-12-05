# Batch landings and lym settles at full autonomy into one report mail

Under `beam.autonomy: full` every landing notice, and every stop lym settles on its own, would cost the orch a wake and a turn,
though neither needs its judgement.
This change gives the dobby's hand-backs, chases, run notices and landing notices an event class,
adds the `lym-settle` class for such settles,
and lets a worktree batch the classes that need no judgement into one `[dobby report]` mail per interval.
With the default keys, a run at `full` no longer wakes the orch when it lands: its landing is listed in the next report.
A motif run's Sketch line still goes at once.

## Settlement table

`internal/stopclass` gains four action rows, rendered into the orch's autonomy text and the overview's autonomy block:

| Row | off | halts | full |
|---|---|---|---|
| `orch-wake`: how a run event of a batchable class reaches the orch | orch | orch | setting: `beam.orch_wake_batched` |
| `arbiter-ruling`: the arbiter rules a decision finding the record does not settle, after the scope closed | none | none | lym |
| `hard-cap-extend`: one extra review round at the hard cap with an open BLOCKING finding | none | none | lym |
| `landing-rerun`: re-run a landing halted on transient failures only | none | none | lym |

This change adds a caller for `orch-wake` alone; the other three rows declare answers that no code asks for yet.
The `set-triage-keys` row now also covers the two new config keys.

## Event classes and delivery

`hubevents.Event` and `hubevents.Draft` gain three optional fields, with the JSON keys `class`, `beam` and `delivery`:

- `Class` is `hand-back`, `chase`, `run-notice`, `landing` or `lym-settle`.
- `Beam` is the worktree of the beam the event's run serves.
- `Delivery` is `wake` or `batched`.

A line without them reads with them empty.
`hubevents.BatchableClasses` names `run-notice`, `landing` and `lym-settle`.
A hand-back and a chase always wake the orch:
a standing stall is posted as severe one `beam.halt_chase_min` after its chase,
so a batched chase could reach the operator before the orch.

The dobby tags its events as follows:

- A halt it reads is a `hand-back`, and a `[dobby chase]` line is a `chase`.
- A run notice is a `run-notice`, the parked resume-cap notice and the gate-hold notice included.
  Run notices recorded no event before.
  The gate-hold notice always wakes.
- A landed run's notice is a `landing`.
  The line of a run that ended without landing and a motif run's Sketch line are each a `hand-back`.
- Nothing records a `lym-settle` event yet.

For a batchable class the dobby asks `stopclass.Decide(stopclass.ActionOrchWake, ...)` at the run's own level.
On the `setting` verdict the event is batched when the dobby's own `beam.orch_wake_batched` lists its class.
The key comes from the `beam.yaml` of the run's parent worktree, never from the run's `run_settings`.
A batched event is appended to the event record with `delivery: batched`, and no line goes.
If that append fails, the line is posted at once, and a landing notice stays owed until one of the two succeeds.
To make the failure visible, `hubevents.Recorder.Append`, `boardengine.RecordEvents` and the dobby's `EventRecorder`
now return the append's error; a caller that does not act on it drops it.

## The report flush

Every dobby, whatever its own level, flushes on its scheduling ticks, at most once per `beam.report_batch_min`.
It mails one line per unreported batched event in its scope, naming run, class, actor and why, and nothing when there is none.

- **Scope.** An event belongs to the nearest open parent beam of its run on the board, the prime for a run under none.
  `TaskView.BoardParent` is new and filled for every entry for this.
  An event with no slug, or a slug the board no longer holds, belongs to the worktree its `beam` field names.
  So does an event whose `beam` is a project the board holds as done,
  so that no other dobby mails what that beam's mark already holds.
- **Mark.** `.lym/beam/report-mark.json` (`lymdirs.ReportMarkName`) is a never-tracked cache of reported event ids.
  It holds ids rather than a time, so a line another machine stamped earlier, arriving by replay, is still listed once.
  It advances only after the post went out, and keeps only ids the record still holds.
  A fresh mark lists events from the dobby's start.

Two limits follow from a per-worktree mark and a board-looked-up scope:

- Moving an entry to another project while its batched events are still in the record lists them again
  in the new parent's report.
- Events a beam's dobby had not flushed when the beam landed and was torn down are mailed by no dobby.
  They stay in the event record.

## Config

`beam.orch_wake_batched` defaults to `landing,lym-settle`, and `beam.report_batch_min` to 60.
Both are worktree-wide keys named in `beamsetting`.
Loading `beam.yaml` refuses a class outside the batchable three and a `report_batch_min` below 1.
Finalize's config-change notice never names either key, since only the operator sets them.

## To check by hand

- Batched landing fallbacks, `internal/dobbyengine/reportflush_test.go`:
  a batched landing whose append fails, and at `full` a run that ended without landing or a motif run's Sketch line,
  must each post at once.
  Check that the rows of `TestReportFlush_LandingDelivery` pin all three.
- Finalize's config-change notice, `internal/landingshed/finalize.go`:
  naming either new key there would ask the orch to re-apply an operator-only key on the parent.
  `unnamedBeamKeys` leaves both out, and no test in this change pins that.
- Report scope, `internal/dobbyengine/reportflush.go`:
  the scope by board parent works only if the parent is filled for running and landed entries, not released ones alone.
  Check that `battencli.DobbyTasks` fills `BoardParent` for every entry and that the flush reads that field.
- Class and delivery on the other notices, `internal/dobbyengine/parked.go` and `internal/dobbyengine/gatehold.go`:
  the parked resume-cap notice and the gate-hold notice must each record a run-notice event.
  No test added or changed here asserts either event.

## Merge danger

**Door:** one-way
**Blast radius:** hub
