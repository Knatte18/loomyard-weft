# Farm integration tests fall back to local under load

`farm-tests-fallback-under-load` · Note · bug, gate

## Seen (2026-12-01)

In `dobby-tick-judges-all-runs`, `internal/gatecli` `TestFarmRunPassIsCarried` once ran its inner gate call on this machine instead of the test's own farm, while two other worktrees ran tier2.
It passed on its re-runs.
The test writes no config after `rig.startFarm`, so the config-rewrite race that `7a38ba6ea` worked round for `TestFarmRunMatchesLocal` (note `config-write-non-atomic`) does not explain it.
The farm route seems to fall back to local under load, so a test that asserts a farm host goes red intermittently.

Since `d75ca2c81` (`farm-chooser`), which landed after this sighting, a call also queues locally when this machine is expected to finish first.
The farm wins only a tie or an earlier finish, so a farm holder that has not yet left the queue can send a call here with no fault.
That landing made two farm tests wait for an empty farm or write run records for this reason.

`81ad917b3` (`dobby-tick-judges-all-runs`), which also landed after this sighting, made `callEnv` clear every `LYM_` variable the test process inherited, for every call these tests start.
It also made the `tier6` case of `TestFarmRunMatchesLocal` wait for the farm to connect before its first gate call and print that gate call's output when its host check fails.
It did not change `TestFarmRunPassIsCarried`, and whether the cleared variables caused this sighting is not established.

## Idea

Find why the route falls back under load (`internal/gatecli/farmroute.go`): a dial or grant timeout too short for a loaded machine is the likely suspect.
Check the machine choice (`internal/gatecli/farmchoice.go`) too, for tests that assert a farm host and do not wait for an empty farm.
Make the other farm integration tests that assert a farm host print the inner gate's output and the fallback reason when they get none.
