# Fix gate slot inheritance, stray card-line kills and run record clashes

Five faults in `internal/gateslot`, `internal/gatecli` and `internal/proc`: three behaviour bugs and two docs that described behaviour the code does not have.

## An inherited slot is accepted only from its holder's own tree

`Pool.Inherited` accepted the slot named in `LYM_GATE_SLOT` whenever any process held that slot's lock.
Every later holder reuses the same slot paths.
So a process that outlived the tier run that set the variable, such as a daemon or a session a test started, still carried the path.
A gate call it started found the slot held by an unrelated run, took no slot and ran outside the pool.
`gate test`, red-first's build, the detached front and drift steps all take their slot decision from this check.

`Inherited` now reads the slot's holder record.
It accepts the slot only when the recorded pid is the calling process or one of its ancestors (`proc.IsAncestor`).
For a lock file that does not exist it now answers false, and the probe no longer creates the file in the pool directory.
The holder-record parsing moved into `readHolder`, which `Holders` uses too.

## A superseded card-verify run no longer kills a group that reused its id

A card-verify run wrote its line's process tree to `line.json` and never removed it.
A front that superseded the run killed the recorded group whenever the runner was gone, which is also true of a runner that finished normally.
`KillTree` matched any live process of the group id that started at or after the recorded time.
A later process that reused the id and led its own group passed that check, so the front could SIGKILL an unrelated group.

The runner now removes `line.json` once the line has ended.
`killTreePlatform` now refuses to kill when a live process whose pid is the group id has a different start time from the recorded one.
A record whose leader is dead still kills through the remaining members, which is the case the record exists for: a dead runner's line shell dies with it, and its descendants do not.

## Run records of one process never share a name

A run record and its log are named `<UTC stamp in seconds>-tier<N>-<pid>`.
The stamp was pushed past the previous record's only within one `execution`, and every `runTest` call makes a new execution.
Red-first runs one call per package in one process.
Two of its runs of one tier that ended in the same second wrote the same stem, so the second record and log replaced the first.
The last stamp now lives in one process-wide `stampSequence` (`internal/gatecli/runstamp.go`).
It is a new file because the stamp code would have taken `run.go` past the file-length cap.

## Docs

- The `gatecli` package doc bounded a tier's slot hold by one tier timeout.
  The build step, the attempt, its rerun and the budget re-run all run inside one hold, each under its own timeout, and the doc now says so.
  No cap on the whole hold was added.
- `runCard`'s comment said a plan edited since the front's read is refused.
  Only a plan that no longer parses or no longer holds the card is refused, and any other edit runs the new line.
  The comment now says that; the request does not record the line the front read.

## Design decisions

- `Inherited` accepts a slot the calling process holds itself, as well as one an ancestor holds.
  The fault this fixes comes from unrelated holders, and a process that holds a slot and passes its path to code in the same process (as the drift capture test does) is inside its own slot.
- The gate integration case that checked inheritance from a sibling gate process now checks the reverse: a sibling's slot is not inherited, and the call takes a slot of its own.
  Acceptance from a real ancestor is pinned in `TestInherited` against the test process's parent.
- Bound kept: a reused group id whose new leader has already exited, leaving members behind, still passes `KillTree`'s member check.
  It needs a pid reuse and a leader that exits before the front runs, and `line.json` is now present only for a line whose runner died mid-run.

## Tests

- `TestInherited` adds rows for a slot held by an ancestor, by the caller, and by a pid that names no process.
  It also adds a row for a missing lock file, and every row asserts the check creates no file.
- `TestKillTree` now runs a group with a backgrounded member.
  Its rows are a live group, a group whose leader is gone, a leader whose start time differs from the record, and a group whose members started before the record.
- `TestWriteRecord_TwoCallsOfOneProcessKeepEachRunsRecordAndLog` writes one record from each of two executions and checks that each log keeps its own output.
- The detached card-verify integration step checks that `line.json` exists while the line runs and is gone once it has ended.

## Merge danger

**Door:** two-way
**Blast radius:** gate
