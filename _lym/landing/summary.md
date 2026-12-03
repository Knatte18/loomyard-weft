# gatecli: broad flow tests in place of narrow ones

`internal/gatecli` was the slowest package exempt from the per-package test time budget.
Its tests copied a hub, or built a repository or farm rig, for nearly every case,
and many of them waited out production durations of one to ten seconds.
This change replaces those narrow cases with flows that share one fixture per family of behaviour,
makes the durations they waited out injectable, and moves rules whose corners the narrow cases covered into tier-0 table rows.

## What changed

- **Injectable waits.**
  The slot pool's pause between acquire attempts (2 s) reaches a `test` call through the detach seams,
  and a capped call's front polls its run's exit file at its own poll period through the new `shuttleengine.AwaitAnyEvery`
  instead of a fixed second.
  `AwaitAny` now runs through an internal `awaitAny` that takes the poll period as a parameter.
  Production keeps both values.
  The test helper also takes the CPU watchdog's sample period and the late launch's delay from its environment,
  and the farm attempt and route tests pass a 200 ms pipe delay in place of the 10 s default.
- **Flows over shared fixtures.**
  - `TestGateTest_DetachedRun` (29 subtests, each but two on a hub of its own) became five flows: a run's life cycle,
    slots, launch failures, card lines and uncapped calls,
    with caps and graces of a fraction of a second and held runs released through a file instead of a timer.
    The two calls outside a hub are now `TestGateTest_DetachedRun_OutsideAHub`.
  - `TestGateTest_Scenario` (81 subtests) became nine flows: green record and carry, shared build, single-tier runs,
    slots and status, failed tiers and lints, real `go test` tiers, timeouts and signals, refusals, and the guard step.
  - `TestGateTest_Scopes` (79 subtests) became twelve flows that reset one hub between steps.
  - The red-first Go cases, stray files, failure report, card verify and green record each run over one repository.
  - The farm run tests build four rigs instead of nine: three flows share one each, and the status test keeps its own; the start script's steps share one listener and install directory.
- **Rules at tier 0.**
  New pure functions with table rows: `callExit` (the runner's exit code), `callFailures` (the call's failure bookkeeping),
  `gateLoadRefusal` (loading a gate config), `dropUnconcernedWatched` (the guard scan's watch filter),
  and `farmStatusOf` (the farm status answer).
  New rows also cover the scope form, the `//lym:only` marker rules, env layering, the env override line,
  the halt and stop-on-fail lines, the VSTest results refusals and outcomes, and the farm rerun cause.
- **File lengths.**
  The call's closing rules move from `run.go` to `closing.go`, the guard scan from `scope.go` to `guardscan.go`,
  and the verb-name helpers from `detachfront.go` to `detachrun.go`;
  the three files' length ratchet entries fall to their new lengths.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1` on one machine;
the figure is the package time on go's `ok` line.

| Side | Runs | Median |
|---|---|---|
| Before, `7c522b881` | 66.7 s, 79.4 s, 71.9 s | 71.9 s |
| After, `f8049b9c8` and its parent | 77.5 s, 78.4 s (one flow failed; fixed in `f8049b9c8`), 103.2 s, 81.5 s | 81.5 s over the three passing runs |

The load average was 29 to 51 during every after run; the before runs' load was not recorded.
The medians therefore do not isolate the change, and this description claims no time improvement from them.
A plain `tier1` run of the package at `fa8232de2`, at lower load just before the timed runs, took 51.3 s.
The package's slowest tests remain farm flows, such as `TestFarmRunMatchesLocalAndSeesTheWorktree` and `TestRunFarmAttempt`;
they wait on durations inside the farm listener and server subprocesses that no test seam reaches yet,
and on the limit of three farm rigs at once.

Top-level tests: 143 before (50 at `tier1`, 93 at tier 0), 169 after (63 at `tier1`, 106 at tier 0).
The `tier1` count rises because subtests that each copied a hub became flow tests of their own,
and the tier-0 count because new pure-rule tests carry the rules' rows.
The test results a run reports, top-level tests included, rose from 1,048 to 1,113, most of the new ones tier-0 rows.

## Behaviours the deleted tests pinned that nothing still reaches

- The end-to-end check that a short call joining a long call's run leaves the lease at the later deadline;
  the max-wins rule is now tier-0 rows of `writeLease`, and the join step checks only that the lease moved later.
- The elapsed-time bounds of three detached-run cases: a failed launch ending at once,
  a signalled runner ending a waiting call at once, and the break-even call taking at least two seconds.
  A hang still fails, at the helper's two-minute limit.
- The tier invocation count after a killed runner.
- The red-first call of a hub whose scoper is not go is checked for an envelope without `"ok":true`, not for its parsed `OK` field.
- The `//lym:only` target forms `./...` and `./heldpkg/` as calls of their own, and the narrowed line's `skipping` wording at `tier1`.
- The scope-all step under the template's gate keys.
- The refusal after a failed tier in a call without a gate key, and a lint finding beside a runner crash, as real calls.
- The stray-file line for a name holding a newline and for more files than the cap, now reached only by `internal/gaterun`'s own rows.
- In the farm flows: a clean-history `tier0` choosing the farm in the stalled and cut steps,
  a first farm run taking the base-tree path, and a fresh listener with no earlier lost record.
- Each start script step on a fresh rig; the steps now start from a reset install directory.

## Design decisions

- The farm test files were cut after the farm language seam landed, since that change rewrote them; main was merged first.
- `pair_integration_linux_test.go` was cut with the farm files: its tests build and pair the farm server.
- The .NET gate test and the .NET red-first verdicts stay two tests on their own hubs.
  A shared serial flow over one hub took 51.6 s in a loaded run, against about 15 s for the slowest of the three side by side.
- The farm fallback cases stay parallel subtests on their own rigs; a serial flow over one rig would sum their roughly 25 s each.
- The package's `package_budget_exempt` entry in the gate config is not changed here; the measured times above inform it.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
