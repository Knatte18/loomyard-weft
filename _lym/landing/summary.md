# Read unquoted piecer verdicts and let batten wait on a parked child

A run parked at Dependency-Await, waiting on a dependency still in flight, ended up with the orch.
Two separate defects caused it.

## Batten's Run-Shed failed on a parked child

A run parked at a dependency wait row (Dependency-Await or Ahead-Await) stays `running` but has no driver,
so batten's Inner-Run tried to respawn one.
The child's `lym loom start` refused the parked run with no refusal `kind`.
Batten read that as a failed spawn, and the run's stop went to the orch and was then chased,
although the dobby resumes a parked run itself once its dependencies land.

- `lym loom start` and `lym loom resume` now refuse a parked run with the kind `parked` (`shedrun.StartParkedKind`),
  unless the dobby's `--resume-parked` pass starts it.
- `childSpawnError` maps that kind to the new sentinel `battenshed.ErrChildParked`.
- Inner-Run yields on `ErrChildParked` and records no spawn, as it does for `ErrChildDriverStarting`,
  and names the park as its wait reason.
  `spawnWaits` in `innerrun_spawnconfirm.go` handles both refusals.
- Refused spawns count toward the respawn cap, which bounds the start attempts of a long park.
  Past the cap, the wait reason is the generic running one and no longer names the park.

The dobby's code for parked runs is unchanged: once batten no longer fails on the park, it has no halt to raise or chase.

## The piecer's verdict did not parse

The piecer writes its `why` and `question` as unquoted free text.
A colon followed by a space in either made the verdict file invalid YAML,
and the stop was handed to the orch as "the piecer's verdict does not read", whatever the piecer had decided.

`readPiecerVerdict` now parses through `parsePiecerVerdict`, which tries YAML first.
A file that is not valid YAML is read line by line:

- the first line opening with `verdict:`, `verb:`, `why:` or `question:` sets that field to the rest of the line;
- any other non-blank line continues the field above it;
- `verdict` and `verb` are still decoded as YAML, so quotes and a comment drop off them.

The checks on the parsed verdict are unchanged.
The YAML error is returned when no line opens with a key.

The fix is on the reading side, so it does not depend on the piecer quoting its text correctly.

## To check by hand

- In `parsePiecerVerdict` (`internal/dobbyengine/piecer.go`), the line-by-line reader keeps YAML syntax in a value
  as literal text.
  `verdict` and `verb` are decoded, but `why` and `question` keep any quotes, trailing comment
  or block indicator such as `|-` in the text.
  Decoding them would cut unquoted text at a ` #`, such as before a pull request number.
  Check that this is acceptable in the recorded reason and in the question passed on with an escalation.

## Merge danger

**Door:** two-way
**Blast radius:** runs
