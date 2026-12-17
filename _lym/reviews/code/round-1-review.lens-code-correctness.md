```yaml
lens: code-correctness
outcome: reported
```

Task: trace each function, branch and error path the diff adds or changes (code-correctness lens).

**List: function or branch, case run, result**

*`internal/gateslot`*

| Function or branch | Case run | Result |
|---|---|---|
| `ReadBaselines` | absent file; malformed file | correct: empty record; `ErrDecode` |
| `Holds`, `Of` | nil map; raise exactly at +14 days | correct: no baseline; lapsed |
| `RecordMeasurements` | first, cheaper and costlier cost; new host | correct |
| `RecordMeasurements` | nil `Packages`, `Tiers` and `CPUSeconds` | correct |
| `RecordMeasurements` | held raise: another slug, own slug, two tiers | wrong across attempts (F6) |
| `RaiseBaselines` | fresh raise; raise over a live raise | fresh correct; second wrong (F5) |
| `RaiseBaselines` | unknown package | accepted as ok (F9) |
| `updateBaselines` | malformed file; unknown-key merge of dropped tiers | correct; dropped tiers are not revived |
| `lowerCounts` | mixed lower and higher values | correct |
| `CostFindingLine`, `RisesText`, `BudgetLine`, `WithoutBudgetLines` | one rise; cost line dropped from a report | correct |
| `decodeConfig` | margin -0.1; factor 0, 0.5 and 1 | correct |

*`internal/gatecli`*

| Function or branch | Case run | Result |
|---|---|---|
| `observeBudget` | cached, failed, two binary runs, no cost line | correct |
| `newRatchetPolicy` | outside a hub, copies, checkout, `-run` | correct |
| `newRatchetPolicy` | `-count=5` | wrong (F7) |
| `overruns` | zero baseline, exact boundary, other host, factor 0 | arithmetic correct; inputs unsound (F2, F3) |
| `checkBudget` | time budget 0 | correct: costs still judged |
| `checkCosts` | guard run; no costs; time finding beside a cost finding | correct |
| `checkCosts` fold | passing finalize with tool skips | wrong (F1) |
| `checkCosts` fold | finalize tier 2 against other keys' tier 1 | never judged (F4) |
| `checkCosts` fold | narrowed finalize with a gate-added `-skip` | wrong (F1) |
| `costBaselines` | read error | logged, judges nothing: correct |
| `packageCostRows`, `runReport` | baseline only, cost only, raise only, two tiers | correct |
| `runReportVerb` | malformed baseline file | wrong way forward (F10) |
| `runBaselineRaise` | blank reason; no hub | correct |
| `runBaselineRaise` | origin record read failure | swallowed (F9) |

*`internal/testcost`, `costkit` and the kits*

| Function or branch | Case run | Result |
|---|---|---|
| `testcost.Parse`, `Add`, `CPUSeconds` | whitespace, bad JSON, zero | correct |
| `Start` | socket opens | correct |
| `Start` | socket fails | zero recorded as a real count (F8) |
| `Report`, `end` | `running` nil on a second `Report` | correct |
| `readTrace` | `start` against `child_start` events | correct |
| `sampleSleep` | `[sleep]` and `[sleep, 2 minutes]` headers | header match correct; the figure is unsound (F2) |
| `readStacks` | dump larger than the buffer; at the 64 MB cap | correct |
| `cpuSeconds` | Linux; other platform | correct; 0 elsewhere |
| `tmuxkit` and `lymbin` count calls | before each start | correct |

**Findings**

**F1. BLOCKING, design. `internal/gatecli/ratchet.go`, `checkCosts`, the fold into the baselines**
- **Summary:** A finalize run that skipped tests still sets the least-ever baseline, so a later full run fails with a false cost finding.
- **Farm case:**
  - Five test sites skip through `farmkit.SkipInsideFarmRun`, in `internal/farmserve` and `internal/gatecli`.
  - The farm attempt is judged and folded at `farmroute.go:486`, before `runSkippedHere` runs the skipped tests locally.
  - Their git calls and processes never reach the baseline. Counts are kept across hosts, so a later finalize on this machine exceeds it.
  - The fold also stands when `runSkippedHere` then fails the run.
- **Missing-tool case:** The green record refuses a pass with `ToolSkipped` (`run.go:710-711`). The ratchet has no such check.
- **Narrowed case:** A low-risk finalize narrows its tiers, and `tiers.go:215-221` appends `-skip` to `run.args`. `newRatchetPolicy` reads only `request.args` (`ratchet.go:65`), so the partial run is folded as a whole package's cost.
- **Evidence:** `ratchet.go:156-160`; `farmroute.go:486-490` and `772-816`; `internal/farmserve/namespace_integration_linux_test.go:73`; `internal/gatecli/farmlink_integration_linux_test.go:75`.

**F2. BLOCKING, design. `internal/testkit/costkit/costkit.go`, `sampleSleep`, with the 1 s floor in `ratchet.go`**
- **Summary:** The sleep figure depends on chance and on machine speed, yet it is judged against one least-ever baseline shared by all machines.
- **Quantised:** Each sample adds a full second per sleeping goroutine. Twelve parallel tests polling for 0.9 s read as either 0 or 12 seconds. The tier runs with `-parallel=12`.
- **Ratchets to the luckiest run:** The baseline drifts toward 0, where `allowed` is 1 (`ratchet.go:95`). Two sleeping goroutines in one sample then fail a touched package.
- **Scales with the host:** A test that polls with `time.Sleep` until a process answers sleeps longer on a slower or loaded machine. A Septim baseline can therefore fail Neve. Such loops are common, most of all in `internal/reedcli`.
- **No re-run:** A cost finding has no second measurement to confirm it.
- **Evidence:** `costkit.go:176-192`; `ratchet.go:27-32` and `93-97`; `gateslot/baseline.go:39-41`.

**F3. BLOCKING, design. `internal/gatecli/ratchet.go`, the CPU check in `overruns`**
- **Summary:** CPU time includes `go build` children, so it follows the state of the Go build cache, not the cost of the tests.
- **Case:** `cmd/lym/crosscompile_test.go:58` runs `go build ./...` inside a test, and `cpuSeconds` adds every waited child. A warm cache records a small baseline. The next change to a widely imported package recompiles the tree and passes 1.5 times that baseline with no test changed.
- **Effect:** Any task that touches `cmd/lym` can fail this way, with no re-run. `internal/farmserve/runner_integration_linux_test.go:170` and `lymbin.compile` also build.
- **Evidence:** `costkit/cpu_unix.go:11-17`; `ratchet.go:99-104`.

**F4. BLOCKING, design. `internal/gatecli/ratchet.go`, baselines keyed by `run.number` and written by finalize alone**
- **Summary:** In this hub no baseline ever exists for tier 0 or tier 1, so the gates a task runs while it is written never judge cost.
- **Why:** The finalize key lists tiers 0, 1, 2 and 4, and tier 2 covers 0 and 1. `dropCovered` leaves tiers 2 and 4, and the hub's finalize records show only those two. `darn-write`, `code-burler-fix` and `webster` run as tier 1, where `Of` finds nothing.
- **Effect:** A cost rise first fails at Finalize, or at `adopt`. The answer key says a gate call fails when a touched package rises.
- **Evidence:** `tiers.go:460-475`; `ratchet.go:88-91` and `157`; the hub's `gate.yaml`, its `finalize`, `darn-write` and `tier2` entries.

**F5. MEDIUM, design. `internal/gateslot/baseline.go`, `RaiseBaselines`**
- **Summary:** A second task's raise silently replaces a live raise of the first.
- **Case:** Task A raises the package, then task B raises it. A's finalize now meets `entry.Raise.Slug != slug` and is skipped. B's measurement, which may lack A's code, sets the baseline, and A's next gate fails although A stated its rise.
- **Evidence:** `baseline.go:142-145` and `101-104`.

**F6. MEDIUM, design. `internal/gateslot/baseline.go`, `RecordMeasurements`, the end of a raise**
- **Summary:** The raise ends at the first passing tier run, not when the finalize call passes or the task lands.
- **Case:** Finalize passes tier 2, which sets the raised baseline and clears the raise, and then fails tier 4 or a lint. A sibling without the new test finalizes next and lowers the baseline again. The raising task's next finalize fails on the rise it already stated.
- **Same cause without a raise:** A task that cuts tests and never lands leaves its lower baseline for every sibling that still has them.
- **Evidence:** `baseline.go:99-107`; `ratchet.go:156-160`, which runs per tier run and not per call.

**F7. MEDIUM, design. `internal/gatecli/ratchet.go`, `newRatchetPolicy`**
- **Summary:** Words after `--` that change the cost without filtering tests leave the ratchet on.
- **Case:** `lym gate test --tier 2 ./internal/x -- -count=5` runs the tests five times in one binary. The counts are about five times the baseline, so a touched package gets a cost finding. `-race` raises CPU the same way, and `-short` in a finalize call would lower the baseline.
- **Evidence:** `ratchet.go:65`; `emptytier.go:25`, where `filterFlags` holds only `run`, `skip`, `list` and `bench`.

**F8. LOW, design. `internal/testkit/costkit/costkit.go`, `Start`**
- **Summary:** When the trace socket does not open, the line still reports `git_calls: 0` as a measurement.
- **Case:** A passing finalize folds that 0 in as the least count. Every later normal run of the package then exceeds it, and only a raise clears it. The stderr note reaches no reader of the record.
- **Evidence:** `costkit.go:86-99`; `baseline.go:171-173`.

**F9. LOW, design. `internal/gatecli/baselineraise.go`, `runBaselineRaise`**
- **Summary:** Two inputs report success for a raise that does not do what it says.
- **Unknown package:** `raise ./internal/gatecli` returns ok and stores that string as a key. The real import path keeps its baseline, so the finding repeats.
- **Unread origin record:** `originSlug` only logs a read failure and returns "". The raise is stored with no task, so the task's own finalize cannot end it for 14 days.
- **Evidence:** `baselineraise.go:77-81`; `runparentlock.go:15-25`.

**F10. LOW, design. `internal/gatecli/report.go`, `runReportVerb`**
- **Summary:** A malformed baseline record fails the whole report with "re-run the same command", which cannot mend it. Only the next finalize fold or a raise replaces the file, and the rest of the report does not need it.
- **Evidence:** `report.go`, the `ReadBaselines` error branch; `baseline.go:151-163`.

**Tool calls (3 of 6)**
- `SkipInsideFarmRun` callers, `runSkippedHere` and `skippedTestsRun`: the manifest had the farm check but not how the skipped tests are run and judged.
- `state/keep.go` and `coreDerivation`: needed to check that dropped tiers stay dropped and that a narrowed finalize carries watch skips.
- Sleep-polling tests, in-test `go build` calls and the runtime's goroutine header: needed as concrete inputs for the sampler and the CPU check.

I created no throwaway repository.
