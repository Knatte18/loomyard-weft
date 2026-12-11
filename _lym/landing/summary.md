# Report the run-engine bug hunt

Adds `docs/research/bug-hunt-runs.md`, a read-only hunt for faults that break a run or lose data in the run engine:
`battencli`, `battenshed`, `loomengine`, `loomcli`, `loomshed`, the `shed*` packages, `landingshed`, `landingqueue`, `runfsm`, `parentlock` and `tenderengine`.
The report is listed in `docs/research/README.md` under the retro section with the standard preamble, status `open`.

## What the hunt found

Every fault was confirmed by reading the code at `61479d0b2`; nothing was run.
The dominant pattern is a record later passes act on, written with a truncating `os.WriteFile`,
whose reader treats a torn file as a hard error or as absent, while sound records beside it use the atomic helpers.

The twelve most harmful faults were filed as bug notes, ranked by harm:

- `circling-decision-torn-wedge` — a torn circling decision file refuses every retry and wedges the review round.
- `arbiter-attempt-torn-record` — a torn arbiter `attempt.json` fails every arbiter listing of the run.
- `tackler-attempt-torn-record` — a torn tackler attempt record fails the driver at every tackler stop.
- `aligntip-drops-task-base` — any merge-record read error replaces the record and drops its task base.
- `step-envelope-torn-finished` — a torn step envelope record reads as a finished step.
- `decision-record-inplace-write` — the decision replace verb writes and rolls back the record in place.
- `arbiter-applied-before-goto` — the applied mark outlives a failed relaunch status write.
- `parentlock-zombie-holder` — an unreaped zombie lock holder reads as live.
- `tender-resume-hold-unlocked` — tender resume reads the adopt hold outside the pause record's lock.
- `seedchild-override-record-torn` — a torn override record leaves stale run settings in force.
- `shedengine-doc-states-yield` — the shed docs omit the `cancelled` state and misstate a yield.
- `loop-failed-stop-dropped` — a dropped failed-stop write leaves the run `running` with no record of the failure.

The report lists the faults left unfiled with the reason for each, the places read and found sound, and the files read only in part.

## Design decisions

- Large files were read in their writing, locking and waiting spans and grepped for the rest; the report names them so a second hunt knows where to start.
- Faults whose harm depends on a consumer not traced, or that are documented as intended, were left unfiled and listed instead.

## Merge danger

**Door:** two-way
**Blast radius:** docs
