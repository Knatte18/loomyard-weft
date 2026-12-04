# Gate fixer reply

## Fixed (commit `add1217bd`)

- `TestDecodePairing/FieldNames`: the pinned `farmwire.TierCommand` field names lacked `env,omitempty`.
- `TestFarmRunRequest`: the expected tier command with a build lacked the target quoting (`go test './a'`).

## Left

- `TestFarmListenerLifeCycle`, the `shared build` row of `stayLocalWithoutAFarm` (`internal/gatecli/farmrun_integration_linux_test.go:441`).
  The row asserts that a `shared_build` tier run passes locally with no try of the farm.
  Commit `5f93c5e03` deliberately sends such a tier to the farm, and the output shows the new behaviour:
  the call tries the farm, says `tier5 runs on this machine, not the farm`, then builds and passes here.
  Clearing it changes the row's intended assertion, which I may not do.
  Two ways to clear it:
  - Take the row out of the stays-local table and assert for tier5 that the call exits 0, says it did not go to the farm, and runs the build locally first.
    This matches the commit and the `TestFarmBar` row it already changed.
  - Keep the row and change the product code so a `shared_build` tier stays local, which contradicts the task's goal.

## Gate after the fix

`lym gate test --gate darn-write` fails only on the row above (tier1: 1 failed); the guard tier0 run passed.
The gate lints no comments; my edits touch none.
