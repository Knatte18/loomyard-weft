# Read unquoted piecer verdicts and let batten wait on a parked child

A run parked at Dependency-Await, waiting on a dependency still in flight, ended up with the orch.
Two separate defects caused it.

## Batten's Run-Shed failed on a parked child

While a run is parked at a dependency wait row (Dependency-Await or Ahead-Await), it stays `running` but has no driver.
Batten's InnerRun row therefore tried to respawn the driver.
The child's `lym loom start` refused the parked run, as the act rule says it should, but the refusal had no `kind`.
So `childSpawnError` passed it through as a plain error, and the row failed the spawn.
Batten then stopped at Run-Shed with a stop for the orch.
The dobby chased that stop as unsettled, even though the dobby resumes a parked run itself once its dependencies land.

- `shedrun.StartParkedKind` (`parked`) is a new refusal kind.
  `refuseByAct` in `internal/loomcli/ownercheck.go` writes it for a parked run.
  This covers `lym loom start` and `lym loom resume` unless the dobby's `--resume-parked` pass starts the run.
- `childSpawnError` maps that kind to the new sentinel `battenshed.ErrChildParked`.
- The InnerRun row yields on `ErrChildParked` and records no spawn, the same way it already handled `ErrChildDriverStarting`.
  It also writes the park as the wait reason in the row's reason file.
  Both waiting refusals are now read in one place, `spawnWaits` in `innerrun_spawnconfirm.go`.
  As a result `innerrun.go` shrinks, and its file-length ratchet entry drops with it.
- Refused spawns still count toward the respawn cap, so a long park costs at most the capped number of `lym loom start` calls.
  The dobby's resume pass resets that count, as it did before.

The dobby already skips parked runs in its run notices and knock-off chases, so its code is unchanged.
Once batten no longer fails on the park, there is no halt for the dobby to raise or chase.

## The piecer's verdict did not parse

The piecer writes its `why` and `question` as unquoted free text.
A colon followed by a space in either value made `verdict.yaml` invalid YAML (`mapping values are not allowed in this context`).
The stop then went on to the orch as "the piecer's verdict does not read", even when the piecer had settled it.

`readPiecerVerdict` now goes through `parsePiecerVerdict`.
That function tries YAML first.
If the file is not valid YAML, it reads the file line by line:
- a line that starts with `verdict:`, `verb:`, `why:` or `question:` sets that field to the rest of the line;
- any other non-blank line continues the field above it.

The checks on the result are unchanged, so a bad verdict or verb still waits for the deadline and is then handed on with a reason naming the field.
The YAML error is returned only when no line starts with a key.

## Design decisions

- The fix is on the reading side, not in the piecer's prompt.
  Asking for block scalars would add a new way for the writer to slip, and the reader would still have to cope with it.
- Batten waits on a park by yielding, not by halting.
  A halt would still reach the orch and be chased.
  A yield leaves the resume to the dobby, which already owns it.

## Tests

- `TestPiecer_RunNotice` gets a row: a settled verdict whose unquoted `why` contains a colon is now settled.
- `TestInnerRun_SpawnsUntilASpawnIsConfirmed` gets a row: a spawn refused as parked yields and records no spawn.
- `TestChildSpawnError` gets a row: the `parked` kind wraps `ErrChildParked` and no other sentinel.
- The parked-run integration test checks that a start without `--resume-parked` is refused with the `parked` kind.

## Merge danger

**Door:** two-way
**Blast radius:** batten
