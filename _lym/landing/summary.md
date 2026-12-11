# Fix gate slot inheritance, stray card-line kills and run record clashes

Five faults in `internal/gateslot`, `internal/gatecli` and `internal/proc`:
three behaviour bugs, and two comments that described behaviour the code does not have.

## A slot is inherited only from the caller's own process tree

`Pool.Inherited` accepted the slot named in `LYM_GATE_SLOT` whenever any process held that slot's lock.
Every later holder reuses the same slot paths.
So a process that outlived the run which set the variable, such as a daemon or a session a test started, still carried the path.
A gate call it started found the slot held by an unrelated run, took no slot and ran outside the pool.

`Inherited` now also reads the slot's holder record.
It accepts the slot only when the recorded pid is the calling process or one of its ancestors (`proc.IsAncestor`).
For a lock file that does not exist it answers false, and the probe no longer creates the file in the pool directory.

## A superseded card-verify run no longer kills a group that reused its id

A card-verify run wrote its line's process tree to `line.json` and never removed it.
A front that superseded the run killed the recorded group whenever the runner was gone,
which is also true of a runner that finished normally.
`KillTree` accepted any live member of that group id that started at or after the recorded time.
A later process that reused the id and led its own group passed, so the front could SIGKILL an unrelated group.

The runner now removes `line.json` once the line has ended.
On Linux, `KillTree` now kills nothing when a live process whose pid is the group id has another start time than the record.
A group whose leader is dead is still killed through its remaining members.
The check applies to every `KillTree` caller,
including a shed loop's dead-step kill (`killStepTree`), pair teardown's loop kill (`killLoop`) and `internal/gaterun`.

## Run records of one process never share a name

A run record and its log are named `<UTC stamp in seconds>-tier<N>-<pid>`.
The stamp was kept past the previous record's only within one `execution`, and every `runTest` call makes a new one.
Red-first runs one call per package in one process,
so two of its runs of one tier ending in the same second wrote the same name, and the second replaced the first.
The last stamp is now process-wide (`internal/gatecli/runstamp.go`).

## Docs

- The `gatecli` package doc bounded a tier's slot hold by one tier timeout.
  The hold spans the build step and a crashed build's rerun, then the tier's attempt, its rerun and the budget re-run,
  each run under a timeout of its own.
  The doc now says so; no cap on the whole hold was added.
- `runCard`'s comment said a plan edited since the front's read is refused.
  Only a plan that no longer parses or holds the card is refused, and after any other edit the plan's current line runs.
  The comment now says that.
- The comments on drift's `acquireSlot` and `PlacementFacts.InheritedSlot` state the new inheritance rule.
- The gate bug-hunt study under `docs/research/` records these faults as fixed.

## Design decisions

- `Inherited` accepts a slot the calling process holds itself, as well as one an ancestor holds.
  The fault comes from unrelated holders, and the drift capture test passes its own lease's slot within one process.
- One bound remains in `KillTree`:
  a reused group id whose new leader has already exited, leaving members behind, still passes the member check.
  This holds for any record `KillTree` is given, the shed loop's recorded step tree as much as `line.json`.
  It takes a record that outlived its group and then a pid reuse.

## To check by hand

- Gate-level coverage of a descendant inheriting its holder's slot, in `internal/gatecli/test_integration_test.go`.
  A real descendant gate call running inside its ancestor's held slot without acquiring
  is what keeps a nested call from deadlocking on a full pool.
  The subtest `a held slot is inherited by a descendant of its holder and by no other call` has the holding tier
  start such a call and also checks that a sibling takes a slot of its own.
  Check that it covers the path.

## Merge danger

**Door:** two-way
**Blast radius:** proc
