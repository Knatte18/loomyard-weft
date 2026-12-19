```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Functions and branches, the case run, and the verdict**

- `wholeSlowestTests` (budget.go:205), whole-tree call whose key holds back `//lym:only` tests. `tiers.go:226` appends `-skip ^(...)$` to `run.args`, so `isFilterFlag` matches and the function returns nil for every package. **Wrong** (F1).
- `wholeSlowestTests`, a farm or local run where one package's test skips because the host lacks a tool. The package passes, so `measured` is true and `failed` is false. The skipped test sends no pass event, so it is missing from `tests`, and the package is still listed as run whole. **Wrong** (F2).
- `wholeSlowestTests` with nil times (vstest and junit counters) and no args: the loop runs over a nil map and returns nil. Correct.
- `wholeSlowestTests` with `-count=1` or `-count 1`: `changesCost` returns false and the tests are kept. Correct. With `-race`, `-short` or `-cpu=4` among the words after `--`, it returns nil. Correct, by its contract.
- `wholeSlowestTests` on a package answered `(cached)`: `measured` is false and the package is left out. A package that failed has `failed` true and is left out. Correct.
- `wholeSlowestTests` on a guard step: its args carry `-run`, so it returns nil. Correct.
- `wholeSlowestTests` on a run the memory guard or a timeout stopped: a killed binary's package closes with a fail and is dropped. Packages that passed before the stop are kept, and those are whole measurements. Correct.
- `finishTierRun` (tierrun.go:513–514,523): one `times` map feeds both the record and `packageTimes`, and `wholeSlowestTests` does not change it. Correct.
- Farm path (farmattempt.go:741): the farm record gets `SlowestTests` from the farm counter. `runSkippedHere` does not merge in the times of the tests it runs locally, so this feeds F2.
- `runReport` selection (report.go:320–327):
  - A carried record holds no `SlowestTests`; a no-verdict or abandoned record hits `continue` first. Correct.
  - Two records with equal `Start`: `After` is strict, so the first one seen wins. That is deterministic for a given record order. Correct.
  - A package whose newest whole-tree run failed keeps the older passing run's tests, which matches the "newest run that measured each package" wording. Correct.
- `runReport` with a `--since` filter: `reportKeeps` runs first, so older tests drop out. This matches the test's third row. Correct.
- `tierRunFiguresOf`:
  - No `PackageCosts` (ratchet off, guard step, vstest): `CPUSeconds` is nil and the key is omitted. Correct.
  - Two costs: the sum lands in a fresh local each call, so no pointer is shared. Correct.
  - A partly carried record: `PartlyCarried` is set and the wall time is the rest's only. Correct.
- `slowestTestRows`:
  - Empty map: returns `[]` (not nil), which renders as a JSON array. Correct.
  - 25 rows in one tier: the sort is total (tier, seconds descending, package, test). `slices.DeleteFunc` calls its predicate once per element in order, so the first 20 per tier are kept. Correct.
  - Map iteration order does not leak, because the sort has a full tie-break. Correct.
- `slowestTestRows` with one package holding more than 5 slow tests: only 5 reach the record. The summary states this. Correct as documented.

**Findings**

**F1. BLOCKING, design: whole-tree runs whose key holds back `//lym:only` tests record no slowest tests at all.**
- Location: `internal/gatecli/budget.go:206` (`wholeSlowestTests`), called from `tierrun.go:514` with `run.args`.
- Cause: `tiers.go:226` sets `run.args = append(request.args, watchSkipArgs(names)...)` whenever `request.held` is non-empty, and `watchSkipArgs` emits `-skip` (`tiers.go:337`). `isFilterFlag("-skip")` is true (`emptytier.go:25,88`), so the whole tier run gives `slowest_tests: nil`.
- Reach: `request.held` holds every `//lym:only` test that the call's key is not marked for (`only.go:71`). 47 `_test.go` files under `internal` and `cmd` carry `//lym:only`. So a whole-tree `finalize` or `--all` call on this repository very likely holds tests back, which leaves `slowest_tests` empty in practice. This defeats the goal's first point.
- Contradicts the summary: the summary says this is "the same rule the cost ratchet uses", but `addMeasurement` (ratchet.go, `len(run.skip) &gt; len(run.held)`) does treat a run that skips only held tests as whole. `emptyTierFailure`'s doc (emptytier.go) also notes that the run's args carry gate-added filters and reads the call's own `request.args` instead.
- Fix: judge the filter and cost words on the call's own words (`request.args`), and leave out only the packages whose held or watched tests were skipped. Alternatively, mirror `addMeasurement`'s rule.

**F2. MEDIUM, design: a package with a tool-skipped test is recorded as "ran whole".**
- Location: `internal/gatecli/budget.go:211`.
- Cause: a test skipped for what the host lacks (`result.toolSkips`) sends no pass event, so its package still counts as measured, passed and whole.
- Effect: its slowest test, often the tool-dependent one, is missing from `slowest_tests`. On a farm run, the tests moved back with `runSkippedHere` (farmroute.go) are never merged in either.
- Contradicts: `addMeasurement` drops exactly these packages ("So a package with a skip for what the host lacks is left out"). The record's doc (runlog.go hunk, "each package the run ran whole") is therefore not true for them.
- Fix: drop the packages named in `counter.ToolSkips()` from the list, as the ratchet does.

**Tool calls**
1. `grep`/`sed` on only.go, the `rerunInSlots` record writes and `watchSkipArgs`. My context lacked how `request.held` is computed, how common `//lym:only` is, and the exact skip words. It showed that budget re-runs write no record of their own.

No throwaway repositories were created.
