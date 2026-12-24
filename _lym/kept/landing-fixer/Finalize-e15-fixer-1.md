verdict: fixed

## Parent changes

## Fixes

- `710725e8a` fixes `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` in `internal/viewcli`: its hub lay in a directory named after the test, so the path of the listener's `farms.sock` passed 108 bytes, and the task branch makes a pairing fail when that socket cannot be bound. The test now copies its hub with the new `hubforge.WithShortTempDir`, which also replaces the private copy of that helper in `internal/gatecli`. No assertion changed. Tier 2 of `internal/viewcli`, `internal/hubforge` and `internal/gatecli` passed on the farm machine, as did vet and the guard tests.
