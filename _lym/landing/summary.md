# Driver: stop identity, halt count at a row, four facts per hand-back

A stop that leaves no history entry, such as a producer error that leaves the run `failed`, had a stop key equal to the next such stop at the row.
So it was neither counted toward the third halt at a row nor recorded anywhere a reader could find it.
This change gives the Go driver a stop record, one count over the whole history, and four facts on every hand-back.

## What changes

- **Stop identity** (`internal/sheddriver/stopidentity.go`, `internal/shedrun/stoprecord.go`).
  The driver keeps `shedrun.StopRecord` at `shedrun.StopRecordFile`, beside the settle records and written through `internal/state`.
  It closes the open stop before each step and opens a new identity when the step ends in a stop.
  A restarted driver that finds the record's stop open at the run's stop key takes the identity over.
  At a halted run with no open stop at its key, it opens one before its first step and writes an `opened` settle record,
  so a stop that a driver persisted and died before recording still counts.
  The record holds the open stop's key, the history index of its halt entry when it has one, its class and the four facts once handed back.
- **Settle records** gain `stop_id`, `class` and `history_index`, filled for every record of the stop the driver tracks.
- **One count** (`sheddriver.CountAtRow`) returns the halt count at a row and lym's settles of a class there, both over the whole history.
  A halt entry (a Stuck at the row with no `routed_to`) counts one plus its `repeats`.
  An Awaiting entry counts once when a hand-back of a review escalation names it.
  A stop with no history entry counts once through its identity.
  A settle record adds no stop of its own.
  A stop of no class counts nothing: a network wait, a re-step of an interrupted step and a wait by design.
  A pause counts nothing either.
  lym's settles are the rule table's re-steps of the class at the row.
  Neither count ever restarts, so the repair count's restart after a long wake (`wakeRestartGap`) restores no bound.
- **Four facts on every hand-back.**
  The hand-back reads its verdict from `stopclass.Settle` for the stop's class, the run's level and the two counts.
  It records `class`, `settle`, `halts_at_row` and `halt` on the stop record.
  When the stop left a halt entry, it also writes them on that entry through the new `shedengine.RecordHaltFacts`.
  The facts are `shedengine.HaltFacts`, embedded in `HistoryEntry`, and a fold into the entry clears them.
  Every notice of the hand-back ends with `; class: …; settle: …; halts_at_row: …; halt: …`, which the existing `; autonomy: …` stamp follows.
  `halt` is `shedrun.HaltKey`: the stop key's fields and the identity joined, so two stops never share a key.
- **Wiring.** loom (`internal/loomcli/drivewiring.go`) and batten (`internal/battencli/drive.go`) wire the stop record, the status write and the autonomy level.
  The level is `hubgeom.Autonomy` converted with `stopclass.Level(level)`.
  Both stage the stop record in their records commit beside the settle records.
  loom's arbiter seam gains `BudgetEscalation`, read from the pending escalation's cause, so a `budget` escalation's stop carries that class.

## Design decisions

- The driver classifies only the stops it can already tell apart.
  An ownership error is `owner-halt`, a paused run `pause`, a landing halt `landing` and a bounce-budget halt `bounce-budget`.
  An awaiting stop is a review or budget escalation when the arbiter seam says so.
  Every other stop is `unnamed`.
  The classes of agent launch failures, board claims and gate attempts need the stop kinds a later change raises where those stops start.
- A verdict of `lym` is handed back as `orch`: the driver did not settle the stop, so every hand-back reads `settle: orch` or `settle: operator`.
- An awaiting stop that is no review escalation, such as a split approval or a pull request review, is a wait by design.
  Its hand-back records no facts and its notice carries no stamps.
- A driver with no stop record path keeps the record in memory and opens no identity at a stop it finds at start,
  since without the record it cannot tell an unrecorded stop from a recorded one.
- The four facts live on a history entry only while it records the newest halt there.
  The next transition's entry or a fold supersedes them, and a fold clears them.

## Tests

- `TestCountAtRow` pins the count over halt entries with repeats, routed Stucks, entry-less stops and their settle records, network waits, interrupted re-steps, a pause, a build hand-over, arbiter resumes and accepts, handed-on review and budget escalations, waits by design, other rows, records without an identity, and lym's re-steps an hour apart.
- `TestGoDriver_RepeatedFailedHandBacks` runs three failed stops at one row, each handed back and resumed.
  Under `true` and `unattended` the third reads `settle: operator`, under `false` none does.
  Each gets its own key, and the facts sit on the stop record and on the notice.
- `TestGoDriver_HaltCountCountsEarlierStops` pins that two earlier stops lym re-stepped make the third severe.
  It also pins that a stop a dead driver left unrecorded gets an identity of its own before the step.
- `TestGoDriver_RestartAtABlockedStop` pins the takeover of an open identity, a new identity over a closed one, and the facts written on the halt's history entry.
- `TestRecordHaltFacts`, a fold row in `TestAppendOrFold_Folds`, and rows in the settle-record, path and commit-pathspec tests cover the new fields and files.

## Merge danger

**Door:** one-way
**Blast radius:** sheddriver
