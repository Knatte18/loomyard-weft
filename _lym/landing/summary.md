# Hold each Go test package to a cost baseline beside its time budget

Wall seconds make a poor ratchet for a test package.
They depend on the machine, which can make one roughly three times as fast as another, and on its load.
A generous `gate.package_budget_exempt` entry also lets a package grow back unnoticed.
This change adds a second check beside the wall-second budget.
Each package is held to what it costs, measured in counts that do not depend on the machine or its load,
and in CPU time compared only on the same machine.

## Measuring a test binary

- `internal/testcost` is a new stdlib-only leaf package.
  It declares the cost line a test binary prints once its tests have run, `lym test cost: {…}`, and is its sole parser.
- `internal/testkit/costkit` is a new kit, and `tmuxkit.Main` starts it before the tests and prints its line after them.
  Every package whose `TestMain` runs through `tmuxkit.Main` is measured. The line holds:
  - **git calls**: every git process anywhere in the binary's process tree.
    The kit points `GIT_TRACE2_EVENT` at a datagram socket in the run directory and counts each process's `start` event.
  - **processes**: those git processes, plus every process a kit starts itself.
    These are tmuxkit's tmux commands and lymbin's builds, lym runs, farm starts and tenter approvals.
  - **tmux servers**: every server tmuxkit starts.
  - **sleep seconds**: goroutines asleep in `time.Sleep`, sampled from `runtime.Stack` once a second.
  - **CPU time**: user and system time of the binary and of every child it waited for (`getrusage`), on Linux and macOS.
- Limits on what is counted:
  - A process that the code under test starts outside git and the kits is not counted.
  - A git started with an environment that drops the trace variable is not counted.
  - A timer wait inside a `select` is not counted as sleep.

## Judging and keeping baselines

- The go-json counter adds a package's cost line to its measurement the same way it adds its time.
  It skips cached results and failed runs.
- `gateslot` gains the cost baseline record, `package-baselines.json` in the hub's gate directory under Bolt's `.lym`.
  For each package and tier it keeps the lowest counts measured, and the lowest CPU time per machine.
  - `RecordMeasurements` only lowers a baseline. It sets a missing one.
  - `RaiseBaselines` is the only way up.
  - A record that does not decode is replaced.
- After the time budget, `checkBudget` now runs the cost check (`internal/gatecli/ratchet.go`):
  - A count fails when it rises past its baseline by more than both `gate.package_count_margin` (template 0.2) and a small fixed floor:
    2 processes, 2 git calls, 1 tmux server or 1 second of sleep.
  - CPU time fails when it rises past both `gate.package_cpu_factor` (template 1.5) times the baseline and the baseline plus one second.
    It is judged only against the baseline of the machine that ran the tests.
  - A package the change touches that fails either check gets a cost finding.
    The finding fails the run as a budget-only failure, and the closing budget line names the package.
  - A package the change does not touch gets a notice line instead.
  - A package with no baseline is judged by `gate.package_budget_sec` alone, which stays the wall-second upper bound on every machine.
  - Both new keys are guard keys.
- A passing `finalize` run folds its measured costs into the baselines.
- `lym gate baseline raise <package>... --reason <why>` states a needed rise.
  It drops the packages' baselines and keeps them open for the worktree's task.
  Until that task's own passing `finalize` run sets them again, no other task's measurement can set them.
  A rise whose task never lands lapses after 14 days.
- Run records gain `package_costs`, `cost_findings` and `cost_notices`.
  `lym gate report` gains `package_costs`: per package and tier, the baseline, any stated rise, and the newest measured cost with its host.

## Design decisions

- **A separate baseline record.**
  Baselines live in their own record, not derived from the tier run records.
  The run records are pruned after two weeks, and a baseline must outlive that.
- **Only finalize lowers baselines.**
  Only a passing `finalize` run sets or lowers a baseline.
  If any branch could lower one, a task that deletes a slow test would make every sibling task touching that package fail.
- **Per-count floors.**
  Each count's fixed floor keeps small counts and the sampled sleep time from failing on noise.
- **How a rise is stated.**
  A rise must go through an explicit step, so it is a verb with a required reason, and the baseline record names the task that stated it.
  The rise holds the package open for that task only, so a sibling task's `finalize` run cannot lock in the old, lower baseline before the rise lands.
- **`gate.package_budget_exempt` stays.**
  It goes once baselines hold every package, which takes finalize runs after this lands.
- **`runlog.go` split.**
  `runlog.go` lost its budget-line renderers to `budgetrecord.go`.
  That keeps it under the file-length cap, so its ratchet entry is removed.

## Tests

- `TestBudgetJudgment` gains rows for:
  - a touched package whose git calls rise past their margin (a finding);
  - an untouched one (a notice);
  - CPU time past the factor on the machine that holds the baseline (a finding);
  - the same CPU time on a machine whose own baseline allows it (passes);
  - a package with no baseline;
  - a passing `finalize` run lowering a count and a CPU time.
- `TestPackageBaselines` walks one record through setting, lowering, a raise, another task's measurement leaving it open,
  the raising task setting it again, a lapsed raise, and a malformed file.
- The gate config test gains rows refusing a negative margin and a factor between 0 and 1.
- `TestGateReport` gains the `package_costs` rows.
- `TestMeasurement` (tier1) checks the kit's git, process and tmux-server counts, its sleep sampling and its line.

## Merge danger

**Door:** two-way
**Blast radius:** gate
