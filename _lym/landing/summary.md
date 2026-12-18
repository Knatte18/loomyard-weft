# Count farm-skipped tests, accept tierN, say when a tier is carried

Two output faults in `internal/gatecli`.

## Farm skips

A test that fails on the hub's machine stayed green through farm-routed calls while the farm skipped it.
The skip was one line among many.
A passing farm run's skipped tests already run again on the hub's machine on every call but an `upkeep` call with no `--host`,
the landing gate's call included.
The change closes the remaining gaps and makes the skips visible.

- A call whose farm runs skipped tests now closes with a line of its own.
  It counts them, and counts how many of them did not run on this machine either, which the call's verdict does not cover.
  Once a run on this machine followed the farm attempt, a farm skip that run does not report as skipped counts as run,
  even when that run started no test.
  The count comes from `farmSkipTally` in `internal/gatecli/closing.go`, carried on `runEnd` and summed in `callFailures.addRun`.
- A farm attempt's skipped tests that cannot be selected to run alone, after a rerun on a connected peer,
  used to pass with no run on this machine.
  That rerun now fails when the call is not an `upkeep` call with no `--host` (`failOnUnmovedToolSkips`),
  and the failure names `--host local` as the way forward.
  Skips that can be selected still run on this machine after a peer rerun.
- The farm attempt's skips carry through the early exits of the rerun:
  no slots, a failed build, a refused run, and a peer that ran nothing.
  They count as unrun there.

## Tier spelling and carried passes

- `--tier` takes `tierN`, the spelling the gate prints, beside the bare number.
  A word that is neither is refused with both forms as the way forward.
- A tier carried from an earlier pass now prints a line saying it is carried and ran no test.
  The line names the earlier runs' logs, or says the entry names none, and names `--no-carry` as the way to run its tests again.
  The line used to appear only when the entry named logs, and it never named `--no-carry`.

`docs/gate-farm.md` and the `doc.go` and `farmdoc.go` comments describe the new line, the peer rerun failure and the `tierN` form.

Closes #494
Closes #495

## To check by hand

- A farm-skipped test that also skips on this machine passes the call, the landing gate's included.
  The closing line counts such tests but names none.
  Check in `internal/gatecli` whether that is acceptable, or whether the landing gate should fail on them.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
