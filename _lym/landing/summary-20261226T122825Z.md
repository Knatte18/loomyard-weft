# Drop the fake seat engine from the queued-Finalize test

`TestFinalizeQueue_RunsLandOverOneHub` ran a culprit leader's fixer step on `spentFixerSeats`,
a hand-written stand-in for `internal/seatengine`.
`PATTERN-test-stand-ins` bars a stand-in for a module of this repository, so the type is deleted.
Only tests change.

- The flow's shared landing deps now allow no fixer turn and wire no fixer seats.
  A run whose gate fails therefore ends in the landing stop, and no phase can start a fixer.
- The culprit phase still holds that the leader lands nothing, that its merge record names the chain base
  and that its landing failure record names the first chain commit.
- The phase now takes the chain base from the first chain commit's parent,
  and requires exactly two gate runs: the whole chain, then its first commit alone.

## Design decisions

- The phase ends before the fixer instead of driving the real seat engine:
  the kit that would carry the engine, `shuttlefake`, also stands in for `reedengine`, another module of this repository.
- A cap of zero fixer turns is set on the config struct in the test; the config loader refuses that value in a real config.
- The phase no longer shows a culprit leader going on to its fixer, and no other test covers that step.
  The old assertion counted calls to the fake.

## Merge danger

**Door:** two-way
**Blast radius:** tests
