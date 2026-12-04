```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds that guards something critical, I looked for the test that pins it and checked the new tests for redundancy.

**Behaviours and the tests that pin them:**
- **An upkeep call with no `--host` places as farm, and a given `--host` wins** (`gateHost`, `internal/gatecli/farmroute.go:254-268`): pinned by `TestGateHost_AnUpkeepCallWithNoHostGoesToTheFarm` (`internal/gatecli/farmroute_test.go:90-110`). No `gateHost` test existed before the diff (grep found only this one), so it duplicates nothing.
- **An upkeep call with no `--host` lifts the `gate.tiers.&lt;tier&gt;.farm: false` bar, and an explicit `--host auto` keeps it** (`farmBar`, `farmroute.go:159-161`): pinned by the two new `TestFarmBar` rows ("a tier kept off the farm goes on an upkeep call" and "...stays local on an upkeep call whose --host is auto"). The bar's new message is asserted as a literal in the existing rows.
- **A farm pass with skips for a missing program stands when `toolSkipsStand` is set, and a no-verdict attempt is still rerun** (`farmRerunCause`, `farmroute.go:388-405`): pinned by the two new `TestFarmRerunCause` rows. They are rows in the existing table test, not new tests.
- **`runFarm` passes `upkeepOnFarm(e.request)` into `farmRerunCause`** (`farmroute.go:338`): no test pins this wiring. If it broke, an upkeep farm pass with dotnet skips would rerun on this machine again. That costs machine load only: it lands no wrong code, loses no data and corrupts no record or run state. It falls under the "any other single case" rule, so it is no finding.
- **`asksForFarm` prints the bar line on an upkeep call** (it follows from `placeOn` being farm): no test. This is diagnostic output only, not critical, so no finding.

**Findings:** none.
- The new tests are table rows or a new table over a function that had no test.
- Every expected value is a literal, and none is computed the way the code computes it.
- No narrow test that a broad test could hold was added.
- The new no-verdict row with `toolSkipsStand: true` pins the documented promise that a farm attempt with no verdict is still rerun. As a single row it adds no test of its own.

**Tool calls:**
1. I searched `internal/gatecli` tests for `gateHost(`, `TestGateHost`, `lookupGateHost(`, `upkeepOnFarm` and `--gate upkeep`. My context did not show whether a `gateHost` test existed before the diff, or whether any test exercises the upkeep wiring end to end.

I created no throwaway repositories.
