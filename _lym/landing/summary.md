# gatecli tests: farm flows on two farms, a fair and weighted tree bound

`internal/gatecli`'s tier1 and tier2 runs were slow for two reasons.
Every farm flow ran one after another on one farm.
Every heavy test also queued on the binary's bound on heavy process trees,
where tests that asked for one unit kept overtaking a farm test that asked for two.
This change cuts the tier2 time by about a quarter and the time of a gated tier1 run by about a third.
Neither target is met: 20 s at tier1 and 30 s at tier2.
The waits for units now set the package's time.

## Where the time went

Profile runs on the base `239b08d26`, before any edit, with `-count=1 -v`:

| Call | Load | Package test time | Longest test |
|---|---|---|---|
| `--tier 1`, no key | 7.1 | 59.6 s | `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` 58.9 s |
| `--tier 2`, no key | 12.4 | 53.0 s | the same test, 48.4 s |
| `--gate darn-write` (tiers 0 and 1) | 13.6 | 54.0 s | `TestFarmFlowsOnOneLiveFarm` 53.2 s |
| `--gate adopt` (tiers 0 to 2) | 11.1 | 37.7 s | `TestFarmFlowsOnOneLiveFarm` 36.6 s |

- Four tests run only under the `upkeep` key, so a task's own gate never runs them:
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`,
  `TestGateTest_DotnetFixture` and `TestGateRedFirst_Dotnet`.
  A call without a key runs them, and the first two took 30 to 68 s in every such call, before and after this change.
  They set the time of most calls without a key on both sides.
- Under a key, `TestFarmFlowsOnOneLiveFarm` set the time.
  It ran nine flows one after another on one farm.
  The slowest flows varied widely from run to run: the worktree flow took 7 to 15 s, the modules flow 5 to 18 s and the stalled client 2 to 23 s.
- The first tier1 run after the split logged its waits for units (see below).
  Farm tests waited 30 to 39 s, behind tests that asked for one unit and kept taking each freed one.

## Changes

- `TestFarmFlowsOnOneLiveFarm` is split into two tests, each with a hub, listener and farm of its own, which run in parallel:
  - `TestFarmLeaseFlowsOnOneLiveFarm` runs the fallback rows, the attempt rows, the stalled client and the carried pass,
    the status wait that moves to this machine, the cut server and the lost listener.
  - `TestFarmWorktreeFlowsOnOneLiveFarm` runs the runs that match local ones and see the worktree, and the modules a farm lacks.
  Each declares only the tiers its own flows run. No flow or assertion changed.
- `heavytree_test.go`'s bound now serves asks in the order tests make them.
  A test logs a wait of a second or more for units, so a verbose run shows where its time went.
- The bound now weighs a tree by whether it builds anything.
  It has twelve units: a gate tree takes two and a farm tree four, the same share of the bound as before.
  A light tree takes one: a test whose processes build nothing,
  such as the detached-run tests' stand-in gate calls and runners, or the listen, pair and start-script tests, whose farm servers take no run.
- Flow tests whose steps start gate calls one after another now hold their unit for the whole test.
  These are the scopes, scenario and detached-run rigs and `TestGateRunner`.
  Each step used to free its unit and queue for it again behind every other test.
  `TestGateRunner`'s steps had their own hold, which now does nothing, so it is removed;
  the test still takes its units before any step's lease starts counting.
- The 2026-12-07 test-speed study's preamble and index entry record this follow-up; the study stays open for `internal/loomcli`.

## Times

`lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`.
Every pair ran back to back, one call at a time.
Before ran in a checkout of `239b08d26`, and after on this branch's last test commit, `69860393c`.
The first pair of each tier ran before then after, and the second after then before.
**Load** is the 1-minute load average just before the call. **Test** is go's `ok` time, **Wall** the gate's wall time of the tier run.

| Tier | Pair | Side | Load | Test | Wall |
|---|---|---|---|---|---|
| 1 | 1 | before | 6.3 | 40.4 s, failed | 41.7 s |
| 1 | 1 | after | 7.6 | 40.3 s | 44.6 s |
| 1 | 2 | after | 7.1 | 45.1 s | 46.3 s |
| 1 | 2 | before | 7.8 | 47.8 s | 48.9 s |
| 2 | 1 | before | 12.7 | 71.2 s | 72.4 s |
| 2 | 1 | after | 16.8 | 53.4 s | 54.5 s |
| 2 | 2 | after | 15.9 | 57.6 s | 58.8 s |
| 2 | 2 | before | 19.9 | 71.4 s | 72.7 s |

- Tier2: 71.2 and 71.4 s before, 53.4 and 57.6 s after, a cut of 15.8 s (22 %), wider than either side's spread (0.2 and 4.2 s).
  The after side met the higher load.
- Tier1: 40.4 and 47.8 s before, 40.3 and 45.1 s after. The change is within the spread.
  Every one of these calls ran the upkeep-only .NET tests, which took 30 to 46 s and set the time on both sides.
  The failed before call failed in one of them, `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`:
  a farm run of the .NET fixture crashed the CLR (`Internal CLR error. (0x80131506)`, exit 134), a known intermittent crash of .NET farm runs.
- The longest test that a gate runs fell from 35.0 and 36.2 s (`TestFarmFlowsOnOneLiveFarm`) to 26.0 and 26.8 s at tier1,
  and from 63.5 and 64.5 s to 37.1 and 46.3 s at tier2.

Under a key, after side only:

| Call | Load | Test | Wall | Longest test |
|---|---|---|---|---|
| `--gate darn-write` | 12.0 | 34.8 s | 36.3 s | `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` 29.1 s, of it 22.3 s waiting for units |
| `--gate adopt` | 15.9 | 35.2 s | 36.7 s | `TestGateTest_DetachedRun_FrontLifeCycle` 28.7 s, of it 19.7 s waiting for units |

These calls were not paired with before-side calls.
The base's profile calls above give 54.0 and 37.7 s for the same keys at loads 13.6 and 11.1, earlier and not back to back.

## Design decisions

- The bound's size and weights are still unmeasured, as they were when the bound came in.
  The twelve units keep the share of the bound that a tree that builds held before; only a light tree's share is halved.
  A light tree runs stand-in tier commands or an idle farm server, and none of them runs the Go compiler.
  The bound is not raised: no peak memory of the test binary's tree is measured, and the gate's memory guard kills the binary past `gate.memory_quit_mb`.
- The serial flow rigs hold one unit for the whole flow, rather than queue for one at each step.
  With asks served in order, queuing again at each step made a flow wait behind every other ask, once per step.
- The two farm flow tests keep their flows unchanged.
  They split only along what each flow needs from the hub: tiers 8 and 9 and one local slot for the lease flows, tiers 4 to 7 for the worktree flows.

## To check by hand

- Both targets are missed. In the keyed runs every test is under 30 s, and the waits for heavy-tree units make up most of the longest ones.
  The next cut is either fewer unit-seconds or a bound sized from the peak memory of a loaded run.
  That peak is not recorded anywhere today.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
