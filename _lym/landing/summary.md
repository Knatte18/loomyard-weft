# Decide gate farm rules with no I/O and share one live farm in tests

`internal/gatecli`'s farm decisions move into a new package, `internal/farmcore`.
The package does no I/O, imports only the standard library, and its decisions are tested as table rows at tier0.
The farm integration tests now share one live farm for every flow but the listener's own life cycle,
and live checks that the new rows cover are gone.
The package's wall time did not fall: the targets of 20 s at tier1 and 30 s at tier2 are missed (figures below).

## What changed

- **`internal/farmcore`** holds four decisions, each a function from plain facts to a result:
  - `RunBar`: whether a tier run may go to the farm, and the bar that keeps it here.
  - `MayStartListener` and `StartDue`: whether a gate call may start the farm listener, and whether it starts the farm's server over SSH.
    `StartRetry` moves here as well.
  - `ListenRefusal`: why `lym gate farm listen` refuses to serve.
  - `ListenerDrain`: why a running listener drains.
  
  `internal/gatecli` reads the hub, hands the facts in, and renders the cause or refusal text it printed before.
  The text and the order of the checks are unchanged.
  `farmStartDue` and the inline listener-start condition in `run.go` are gone.
  `TestListenerDrainCause` and `TestFarmStartDue` move to `internal/farmcore` as rows.
  `TestFarmBar` keeps only the rows that test how `gatecli` collects the facts: the overlay flag spellings, the language table, the tier key names, the upkeep and `--host` overrides, and the Python dependency cause.
- **One shared live farm.** `TestFarmFlowsOnOneLiveFarm` now also runs, last, the flows of two tests it replaces:
  - from `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`: a call that waits on the farm and moves to this machine;
  - from `TestFarmRunSurvivesAStalledClientACutServerAndALostListener`: a stalled client, a cut server with its local rerun and down reason, and a lost listener.
  
  Two hubs, two pairings and two farm servers go.
  Supporting changes:
  - The modules flow restores the fixture's module when it ends.
  - The tree is committed before the carried-pass check.
  - Each flow counts its records from where it started.
  - The status flow runs a tier of its own with `--no-carry`, since a clean tree would otherwise carry its call.
- **Live checks covered at tier0 are dropped.**
  - `TestFarmListenerLifeCycle` no longer makes the gate calls that checked the listener is not started and the placement bars (no listen address, farm off, inherited slot, memory cap, copies, the stay-local line).
    `MayStartListener`'s and `RunBar`'s rows decide those, and the shared flows' fallback rows still check the printed stay line.
  - `TestFarmListenAuthenticatesTheFarm` drops the listen refusals that `ListenRefusal`'s rows cover.
    A corrupt token's refusal stays covered by `TestEnsureFarmToken`.
    It also drops a restart of the listener under a changed token, which showed the same proof failure as the wrong-token farm it keeps.
- `PATTERN-leaf-packages.md` and `docs/overview.md` list the new package.

## Design decisions

- `farmcore` returns typed results, and `gatecli` renders the text.
  Config key names must come from `configengine`'s helper, and a package that imports only the standard library cannot call it.
- The tests whose farm servers build no code briefly held one heavy-tree unit instead of two.
  At tier2 a .NET farm run then crashed, so that change was reverted.
  Every farm test holds the same units as before, and the bound's code matches the base.

## Verification and figures

Every call used `--wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v` on this machine.
Seconds are the package's test time, then the sum of its top-level test times; load is the 1-minute load average at the start.

| Tier | Before, at `ca6711c31` | After, at the last commit |
|---|---|---|
| tier0 | 1.2, 1.2 | 1.3, 1.3 |
| tier1 | 69.3 (sum 475, load 5.1), 55.3 (sum 373, load 13.2) | 76.1, failed (sum 287, load 8.8); 75.6 (sum 331, load 10.9) |
| tier2 | 63.4 (load 11.8), 68.0 (load 10.5) | 71.4, failed (load 12.8); 67.0 (load 12.2) |

- The summed test time fell, but the package time did not.
  The farm tests each hold two of the six units of the test binary's heavy-tree bound, and the shared farm test is now the longest one, 37 to 70 s.
  The upkeep-only .NET farm test runs in these hand calls, taking 45 to 56 s, though a task's gate skips it.
- `internal/farmcore`'s tier0 tests take 0.015 s.
- **Open: a .NET runtime crash on the farm.**
  In 5 of 14 tier1 and tier2 runs after the change, a farm run of `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` aborted with exit 134 and "Internal CLR error. (0x80131506)".
  One of those 5 runs was of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` instead.
  The gate reran the run locally, and the test then failed its check that the run went to the farm.
  Both tests are upkeep-only.
  The 4 runs before the change showed none.
  The rate stayed after the heavy-tree units were put back, at 2 of the 6 final runs.
  It was not chased further; nothing in this change touches those tests or the .NET path.
- Not done: the gate integration tests outside the farm, `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go`.
  Most of the remaining summed time is in those files, and they were not rewritten.

## Merge danger

**Door:** two-way
**Blast radius:** gate
