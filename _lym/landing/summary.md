# Hold each Go test package to a cost baseline beside its time budget

Test packages grow slow again weeks after each cut, since nothing holds a package to the cost it reached,
and a generous `gate.package_budget_exempt` entry lets one grow back unnoticed.
Wall seconds cannot hold it: they depend on the machine and its load.
This change adds a cost ratchet beside the wall-second budget.
A package the change touches fails `lym gate test` when it costs clearly more than it did,
measured in counts of costly operations and in CPU time compared only on the same machine.

## What is measured

- `tmuxkit.Main` now starts the new `internal/testkit/costkit` and prints one line after the tests, `lym test cost: {…}`.
  `internal/testcost`, a new leaf package, declares that line and is its sole parser.
- **git calls**: git processes in the binary's process tree, counted through `GIT_TRACE2_EVENT` on a datagram socket.
  A git that sets its own event target, or runs without the variable, goes uncounted.
  On Windows the socket does not open and the line is still printed, with no git call counted.
- **processes**: those git processes plus every process a test kit starts itself.
- **tmux servers**: every server `tmuxkit` starts.
- **sleep seconds**: goroutines asleep in `time.Sleep`, sampled from their stacks once a second.
- **CPU time**: user and system time of the binary and the children it waited for, on Linux and macOS,
  less the time of the `go build` runs a test discounts.
- Not counted: a non-git process that a test or the code under test starts directly,
  and a timer wait in a `select` or channel receive.
  CPU time is the only measure that sees them, and it sees waited-for processes, never waiting.
- A binary that inherits a `GIT_TRACE2_EVENT` value, or cannot open the socket off Windows, prints no cost line
  and is judged by its time budget alone.

## How a package is judged

- A count fails past its baseline by more than both `gate.package_count_margin` (template 0.2) and a floor:
  2 processes, 2 git calls, 1 tmux server, or `3*sqrt(baseline+1)` seconds of sleep.
- CPU time fails past both `gate.package_cpu_factor` (template 1.5) times the baseline and the baseline plus one second.
- A tier with no baseline of a package is judged against that of the lowest tier covering it.
- A touched package past its baseline runs once more and fails for the measures past their allowance in both runs.
  The first run stands alone when the re-run judged no cost of the package,
  and a CPU rise stands when the re-run landed on another machine.
  An untouched package gets a notice.
- A call whose words after `--` filter tests or change a run's cost is not judged.
- `gate.package_budget_sec` stays as the wall-second upper bound, and alone judges a package with no baseline.
- Both new keys are guard keys.
- Verify halts now say "time budget or their cost baseline" and name the raise verb.

## How baselines move

- A passing `finalize` call keeps what its runs measured, and the task's landing folds it into the baselines.
  A baseline follows its package down and never rises by itself.
- Only a run of a whole package is kept.
- `lym gate baseline raise <package>... --reason <why>` is the one way up.
  It drops the packages' baselines and holds them open until every task that raised them lands,
  or for 14 days if a task never does.
  A baseline set under a rise names it in `raised_by`.
- The record is `package-baselines.json` in the hub's gate directory, so each machine's hub keeps its own,
  and a rise is stated in the one it applies to.
- `lym gate report` gains `package_costs`: baseline, stated rises and newest measured cost per package and tier.

## Design decisions

- **A separate record**, since tier run records are pruned and a baseline must outlive them.
- **A measurement sets or lowers a baseline only at landing**,
  so a task that deletes tests and never lands cannot fail its siblings.
  A stated rise drops baselines at once.
- **A rise is held open until its task lands**, so a sibling on the old code cannot set the lower baseline back.
- **`gate.package_budget_exempt` stays** until baselines hold every package, which takes `finalize` runs after this lands.
- `internal/gateslot/runlog.go` gave its budget line renderers to `budgetrecord.go` and left the file-length ratchet.

## Check by hand

Untested behaviour includes:

- an inherited trace target (`costkit.Start`), a socket that does not open, and `costkit.DiscountBuild`;
- the cost-changing flags (`changesCost`), the raise refusals (`runBaselineRaise`)
  and a report over a malformed record (`runReportVerb`);
- the landing's call to `Deps.SettleBaselines`, and a batch landing settling its other tasks (`landed`, `landPrefix`);
- a raise dropping its package from a pending measurement (`RaiseBaselines`),
  and the expiry of a pending measurement (`dropStalePending`).

To check:

- [ ] `internal/gatecli/ratchet.go` (`baselineOf`): a lower tier with no baseline is judged against a covering tier's,
  which is lenient for a package with tests of the higher tier.
- [ ] `internal/gatecli/ratchet.go` (`addMeasurement`): a package with a missing-program skip is not kept,
  nor is anything from a run that skipped watched tests.
  A package whose tests always skip on a host gets no baseline there, after a raise too.
- [ ] `internal/testkit/costkit/costkit.go` (`sampleSleep`): sleep is sampled,
  and `gateslot.SleepSlack` with the re-run absorbs the noise.
  Whether the slack covers sleeps correlated across parallel tests is unmeasured.
- [ ] `internal/gateslot/baseline.go` (`KeepMeasurement`): a later passing `finalize` call replaces
  the task's pending measurement, so a tier it carried is not lowered.
  A worktree with no task keeps a measurement that no landing settles.
- [ ] `internal/testkit/costkit/costkit.go` (`Start`): an inherited `GIT_TRACE2_EVENT` is kept,
  so `go run ./cmd/testtiming -resources -pkg ./internal/gitkit -tags tier1` should list git processes.
- [ ] `internal/testkit/costkit/cpu_unix.go`: `go build` runs outside the `DiscountBuild` sites count toward CPU time,
  and how much a build's CPU time varies with the build cache is unmeasured.
- [ ] `internal/testkit/costkit/costkit.go` (package doc): processes and timer waits are counted only in part,
  as listed under "What is measured".

## Merge danger

**Door:** two-way
**Blast radius:** gate
