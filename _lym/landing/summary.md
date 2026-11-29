# sheddriver: give each stop an identity and record four facts per halt

The `stopclass` settlement table decides who settles a stop from its class, the run's `beam.autonomy` level and how
often the run has halted at that row.
The Go driver now supplies those inputs and records the answer.
A stop key (row, history length, state) cannot tell two failed halts at one row apart when neither left a history
entry, so each stop the driver steps now gets an identity of its own.

On a hand-back of a stop in the table, the driver records:

- `class`: the table's class of the stop;
- `settle`: `orch` or `operator`;
- `halts_at_row`: the halt count at the row, which includes this stop only when the count takes it (see Counting);
- `halt`: the halt's key, an opaque string made of the row and the stop identity.

The four go on the stop's history entry when it left one, and always on the new stop record, `go-stop.json`.
Every notice of the hand-back ends with them as `; class: …; settle: …; halts_at_row: …; halt: …`,
batten's own row notices included.
A wait by design, a network wait and a re-step of an interrupted step record and stamp nothing.

This change adds no new automatic retry and posts nothing to Slack: a severe halt is only marked `settle: operator`.

## Design decisions

- **Identity lifecycle.**
  The driver closes the open stop before each step and opens a new identity when the step ends in a stop.
  A restarted driver takes over an open stop at the same stop key.
  At a halted run with no open stop it opens one and writes an `opened` settle record, so a stop left by a driver
  that died before recording it still counts.
- **Counting.**
  `sheddriver.CountAtRow` computes the halt count and the driver's own re-steps of a class over the whole history.
  A halt entry counts one plus its repeats, a handed-on review escalation counts once,
  and a halt with no history entry counts once through its identity.
  Pauses, dead drivers and waits count nothing.
  A hand-over to a newer build counts nothing when the stop left no history entry;
  a blocked stop's halt entry still counts after a hand-over.
  Nothing restarts the count, so a wake that restarts the repair count restores no bound.
- **A verdict that gives the stop to the driver** is recorded as `orch`, since the driver did not settle it.
- **Status writes.**
  `shedengine.RecordHaltFacts` lets the driver write the facts onto an existing history entry,
  changing no other field.
  A fold into an entry clears its facts, since the folded call is a new halt.
- **Precondition-unmet halts.**
  Loom's leave no history entry (`PreconditionHaltsLeaveNoEntry`), so their facts stay off the newest entry.
  Batten's append their own entry and are not flagged.
- **Records.**
  `HistoryEntry` gains `class`, `settle`, `halts_at_row` and `halt`.
  `SettleRecord` gains `stop_id`, `class` and `history_index`.
  Loom's and batten's status commits stage `go-stop.json`.
  The timing report drops `opened` records, which settle nothing.
- **Batten's notice marker** names a stop by its halt key, and by history length only when it has none,
  so a second halt at one history length is noticed.

## Known gaps

- When the step refuses the arbiter's attempt, the hand-back records no facts and its notice carries no `settle:`.
  Its settle record names no row, so an escalation's `Awaiting` entry is not counted through it.
- When the facts of a fresh awaiting stop cannot be read, that hand-back carries no class and no stamp.
- With an unreadable stop record, a resumed open attempt or a refused blocked start opens a new identity,
  so a halt with no history entry can count twice.

## Check by hand

- Batten notices carry the halt stamps: in `battenHandBackNotice` (`internal/battencli/drive.go`) and
  `HandBackNotice` (`internal/battenshed/rownotice.go`), check that `Land` and `Worktree-Teardown` notices end with
  the stamp and that a second halt at one history length is still sent.
- The budget escalation seam: check that `TestLoomArbiterSeam_BudgetEscalation`
  (`internal/loomcli/drivewiring_test.go`) covers the cause comparison and the unwired case of
  `loomArbiterSeam`'s `BudgetEscalation`.
- Class coverage in the driver tests: check that `TestGoDriver_HandBackClassOfAStop`
  (`internal/sheddriver/stopidentity_test.go`) covers the branches of `classOf`.
- Escalation classes across a restart: check in `ensureTracked` (`internal/sheddriver/stopidentity.go`) that a
  restarted driver keeps a recorded `review-escalation` or `budget-escalation`.
- One identity per stop on a refused arbiter attempt (`internal/sheddriver/drive.go`, the `attemptRefused` branch):
  confirm against `internal/shedverbs/step.go` that a refusal's envelope has an empty stop key,
  so `ensureTracked` opens no second identity.
- A wake restores no bound: check the "a wake past the restart gap restores no bound" row of
  `TestGoDriver_HaltCountCountsEarlierStops` (`internal/sheddriver/stopidentity_test.go`).

## Merge danger

**Door:** one-way
**Blast radius:** shed
