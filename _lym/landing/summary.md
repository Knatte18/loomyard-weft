# Batch landings and lym settles at full autonomy into one report mail

Under `beam.autonomy: full` every landing notice and every stop lym settles on its own costs the orch a wake and a turn, though none of them needs its judgement.
This change classes every run event the dobby sends the orch, and lets a worktree batch the classes that need no judgement into one `[dobby report]` mail per interval.

## Settlement table

`internal/stopclass` gains four action rows, rendered into the orch's autonomy text and the overview's autonomy block:

| Row | off | halts | full |
|---|---|---|---|
| `orch-wake`: deliver a run event of a batchable class to the orch | orch | orch | setting: `beam.orch_wake_batched` |
| `arbiter-ruling`: the arbiter rules a decision finding after the scope closed | none | none | lym |
| `hard-cap-extend`: one extra review round at the hard cap | none | none | lym |
| `landing-rerun`: re-run a landing halted on transient failures only | none | none | lym |

Only `orch-wake` has a caller here; the other three rows are declared for the arbiter, review and landing work that follows.
The `set-triage-keys` row now also covers the two new keys.

## Event classes and delivery

`hubevents.Event` and `hubevents.Draft` gain three optional fields, written as the JSON keys `class`, `beam` and `delivery`:

- `Class` is one of `hand-back`, `chase`, `run-notice`, `landing` or `lym-settle`.
- `Beam` is the worktree of the beam the event's run serves.
- `Delivery` is `wake` or `batched`.

A line without them reads with them empty.
`hubevents.BatchableClasses` names `run-notice`, `landing` and `lym-settle`.
A hand-back and a chase always wake the orch, since a chase is followed by a severe post that would reach the operator before the orch saw a batched one.

The dobby now tags each event it records:

- A halt it reads is a `hand-back`, and a `[dobby chase]` line a `chase`.
- A run notice is a `run-notice`; run notices recorded no event before.
- A landed run's notice is a `landing`.
  A run that ended without landing is a `hand-back`, and a motif run's Sketch line is a `landing` that always wakes.

For an event of a batchable class, the dobby asks `stopclass.Decide(ActionOrchWake, ...)` at the run's own level.
On the `setting` verdict, the event is batched when the dobby's own `beam.orch_wake_batched` lists its class.
That key is read from the parent worktree's `beam.yaml`, never from the run's `run_settings`.
A batched event is appended to the event record with `delivery: batched`, and no line goes.
A batched landing's owed memory is dropped only once that append succeeded; a failed append posts the line at once.
To let the dobby see that failure, `hubevents.Recorder.Append`, `boardengine.RecordEvents` and the dobby's `EventRecorder` return the append's error.
Every other caller still drops it.

## The report flush

Every dobby, whatever its own level, runs a flush on its scheduling ticks, at most once per `beam.report_batch_min`.
Each flush reads the event record and lists the batched events in scope that its mark does not hold, oldest first.
The scope is the events of runs whose board entry names the dobby's worktree as parent, or, for an event with no slug or a slug the board no longer holds, whose `beam` names it.
The flush sends one mail with a line per event naming its run, class, actor and why, and sends nothing when there is none.
The mark, `.lym/beam/report-mark.json` (named by `lymdirs.ReportMarkName`), is a never-tracked cache.
It advances only after the post went out, so a failed post is retried on the next tick.
It keeps only the ids the record still holds, so the record's retention pruning bounds it.
Because the mark holds ids, not a time, a line another machine stamped earlier and that arrives by replay is listed exactly once.
A fresh mark lists events from the dobby's start.

## Config

`beam.orch_wake_batched` defaults to `landing,lym-settle`; `beam.report_batch_min` defaults to 60.
Both are worktree-wide keys in `beamsetting`.
`dobbyengine.LoadConfig` refuses a class outside the batchable three, so `hand-back` or `chase` is refused when it is set, and refuses a `report_batch_min` below 1.

## Design decisions

- The flush runs inside the existing tick and adds no wait of its own.
- A motif run's Sketch line carries class `landing`, so every event the dobby sends has a class, but it is never batched.
- `parseTriageTypes` is renamed `splitCommaList`, since `beam.orch_wake_batched` reuses it.
- The wiring in `internal/beamcli/dobbydeps.go` moved the run-notice post and the run-level read into `dobbyevents.go`, which shrinks the file, and its line-count entry drops to 1565.

## Tests

- `internal/stopclass`'s action-row test pins the four new rows, and the existing overview-block test holds the rendered table.
- `internal/hubevents` pins the new keys' JSON form and round trip, and that `Append` returns the error of a lock it could not take.
- `internal/dobbyengine`'s new `reportflush_test.go` runs a dobby against a real event record.
  At full with the default keys, two landings and two lym-settle events inside one interval post no notice and produce one mail listing all four.
  It also checks that events of another beam's run stay out of the mail, and that a line replayed from another machine, stamped before the last flush, appears in the next mail exactly once.
  A second test covers the landing delivery cases: an empty key and the level `halts` each post every landing at once, and a run at full beside a run at halts is batched alone.
  It also checks that a failed post is listed by the next flush.
- `internal/dobbyengine`'s config test pins the new keys' defaults and refusals.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
