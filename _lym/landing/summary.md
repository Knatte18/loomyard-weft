# The upkeep gate's tier runs go to the farm whenever one is up

The upkeep checks (`lym gate test --gate upkeep`) run on the main branch after landings,
and their tier1 and tier2 runs load the hub's machine while other work runs there.
With this change an upkeep call with no `--host` sends its tier runs to the farm whenever one is up.
A tier run stays on the hub's machine while no farm is up, or when a bar or a failed farm attempt keeps it there.

## Changes

- **Placement.**
  `gateHost` returns `farm` for an upkeep call with no `--host` without reading `beam.gate_host`,
  so the call places as `--host farm` does: its runs wait on the farm alone while it is up.
  A call's own `--host` still wins, so `--host local` keeps an upkeep call on this machine.
- **`gate.tiers.<tier>.farm: false`.**
  `farmBar` lets such a tier go on an upkeep call with no `--host`, as it already did for `--host farm`.
  The bar's message names both overrides.
  An upkeep call with no `--host` also prints why a barred tier run stays on this machine.
- **Skips for a missing program.**
  A passing farm attempt in which a test skipped for a program not on the farm's PATH is otherwise run once more on this machine,
  which would bring upkeep tiers back to it.
  On an upkeep call with no `--host` the pass stands.
  The call's output says how many tests skipped, names the first, and gives `--host local` as the way to run them.
  An attempt with no verdict, a resource shortage, a runner crash or a slice-pressure stop is still rerun here.
- **Board-tidy upkeep stencil.**
  It says such a skip line is no failure: no note is filed for it, and the call is not run again with another `--host`.
- `docs/gate-farm.md`, the farm documentation in `internal/gatecli`, the `farm` and `gate_host` config template comments,
  and the related Go doc comments state the new placement.

## Tests

- `TestFarmBar` gains upkeep rows: a `farm: false` tier goes when the call names no host, and stays when its `--host` is `auto`.
- `TestGateHost_AnUpkeepCallWithNoHostGoesToTheFarm` pins that an upkeep call with no `--host` places as farm,
  and that a given `--host` wins.
- `TestFarmRerunCause` gains rows: a pass with a skip for a missing program stands when such skips stand,
  and an attempt with no verdict is still rerun.

## To check by hand

- No live upkeep call was run; the placement tests are the proof here.
  After production carries this change, run the upkeep checks,
  and confirm that each tier run's summary line reads `host farm:<machine>` and its run record names that machine.
- The upkeep tests that start a test farm of their own are unchanged:
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`,
  `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and
  `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` in `internal/gatecli`.
  They were not shown to pass when the call itself runs on the farm,
  and have no skip that names why they could not.
  The skip they share in `newDotnetFarmRig` is for dotnet missing from the PATH.
- `toolSkipsStand` in `internal/gatecli/farmroute.go` keeps a pass with a skip for any missing program,
  dotnet included, with no end condition.
- Statements of which calls override `farm: false` and `beam.gate_host` are spread over config template comments,
  Go doc comments, the bar message and `docs/gate-farm.md`:
  `internal/gateslot/template.yaml`, `internal/gateslot/doc.go`, `internal/gateslot/tiers.go`,
  `internal/dobbyengine/template.yaml`, `internal/gatecli/cli.go`, `internal/gatecli/farmdoc.go`,
  `internal/gatecli/farmroute.go` and `docs/gate-farm.md`.
  Check that each matches `upkeepOnFarm` and `gateHost`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
