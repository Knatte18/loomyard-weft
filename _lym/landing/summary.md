# The upkeep gate's tier runs go to the farm whenever one is up

The upkeep checks (`lym gate test --gate upkeep`) run on the main branch beside the hub's working runs.
Their tier1 and tier2 runs loaded the hub's machine while those runs were working there.
With this change they run on the farm, and on the hub's machine only while no farm is up.

## Changes

- **An upkeep call with no `--host` places as `--host farm` does.**
  `gateHost` returns `farm` for such a call without reading `beam.gate_host`,
  so its tier runs wait on the farm alone while it is up and move to this machine once it is not.
  The call's own `--host` still wins, so `--host local` keeps an upkeep call on this machine.
- **An upkeep call overrides `gate.tiers.<tier>.farm: false`.**
  `farmBar` lets such a tier go on an upkeep call with no `--host`, as it already did for `--host farm`.
  The bar's message now names both overrides.
  Like a `--host farm` call, an upkeep call prints why a barred tier run stays on this machine.
- **An upkeep call's farm pass with skips for a missing program stands.**
  A passing farm attempt in which a test skipped for a program not on the farm's PATH is otherwise run once more on this machine.
  Most upkeep tests need dotnet, which the farm does not have yet, so that rerun would put every upkeep tier back on the hub's machine.
  On an upkeep call the pass stands on the farm, and the call's output names the skipped tests with `--host local` as the way to run them.
  A farm attempt with no verdict, a resource shortage, a runner crash or a slice-pressure stop is still rerun here.
- `internal/gatecli`'s farm documentation, `gateslot.Tier.NoFarm` and `docs/gate-farm.md` state the new placement.

## Tests

- `TestFarmBar` gains rows for an upkeep call: a `farm: false` tier goes when the call names no host, and stays when its `--host` is `auto`.
- `TestGateHost_AnUpkeepCallWithNoHostGoesToTheFarm` pins that an upkeep call with no `--host` places as farm, and that a given `--host` wins.
- `TestFarmRerunCause` gains rows: a pass with a skip for a missing program stands when such skips stand, and an attempt with no verdict is still rerun.

## Design decisions

- **A live upkeep call is not part of this change.**
  The placement tests above are its proof.
  The next upkeep run after a deployed build carries this change should show the placement.
- **No farm-run skips are added to the upkeep tests that start a test farm of their own.**
  They are all .NET fixture tests.
  On the farm today they skip with "dotnet is not on PATH",
  and the root-mode one also skips where the run user has no subordinate uid range.
  Whether they pass inside a farm run once the farm has dotnet depends on the separate work that installs .NET on the farm and fixes the test farm's package install.
  The Go tests that start a test farm already pass in farm runs.

## To check by hand

- After a deployed build carries this change, run the upkeep checks,
  and confirm that each tier run's placement line and run record name the farm machine.

## Merge danger

**Door:** two-way
**Blast radius:** gate
