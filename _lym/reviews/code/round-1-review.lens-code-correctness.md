```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff's changed functions and branches, taking concrete inputs through each path.

**Each function or branch, the case run, and the result**

- **`runSkippedHere`: no local slots** (`rerunOnLocalSlots` returns `cause` "took no slots"). It returns before line 800, so `SkippedRerun` stays nil. Correct.
- **`runSkippedHere`: the local run cannot start** (refusal). The cause is set, so `SkippedRerun` is nil and nothing ran. Correct.
- **`runSkippedHere`: the local build fails** (`buildFailed`, cause set). `SkippedRerun` is nil. The build's own record holds its cost. This matches the runlog.go comment that a record stays nil when the moved tests could not run. Correct.
- **`runSkippedHere`: the moved test passes** (start, run, pass, package pass). `Passed` is 1 and there is one closed launch, giving `{1,1}`. Correct.
- **`runSkippedHere`: the moved test fails.** `Failed` is 1 and the package fail closes the launch, giving `{1,1}`. Correct.
- **`runSkippedHere`: the moved test skips here too.** This gives `{0,1}`. The binary count is correct, but `Tests` leaves out a test that ran up to its skip. That fits the field's own doc ("passed or failed") but not "tests run". LOW, below.
- **`runSkippedHere`: the local run times out, or the gate kills it** (exit not 0, cause ""). The test has a run event but no pass or fail, and the package never closes. `Launches()` drops packages that never closed (counters.go:338), so the record says `{0,0}` although a binary ran until killed. This is cost spent and not recorded. MEDIUM, below.
- **`runSkippedHere`: the local run is a cached result** (the tier's test-cache flag allows caching). The replayed pass events count in `Passed`, while `noBinary` drops the launch, giving `{1,0}`: a test counted as run with no binary started. LOW, below.
- **`runSkippedHere`: the local run's own retry.** It goes through `rerunInSlots` and then `attempter().attempt` directly, with no `retryTier`, so there is no hidden second attempt whose cost could be lost. Correct.
- **`runSkippedHere`: the local run in several copies.** `mergeCopies` adds up `Passed`, `Failed` and `Launches`, so the figures add up across copies. Correct.
- **`runSkippedHere`: the context is cancelled during the local run.** The record ends up abandoned, and the report counts it only in `abandoned_*`, so the new figures are dropped there along with the other counts. Consistent with them.
- **`runReport` call sums: a record whose `SkippedRerun` is nil.** The guard skips it and adds 0. Correct.
- **`runReport` call sums: a replaced first attempt with `SkippedRerun`.** It is excluded by the same `record.Rerun || !rerun[...]` gate as `passed`. Correct, and the test pins it.
- **`runReport` call sums: carried and partly carried records.** They pass through the same branch as the other counts. Consistent.
- **`runReport` call sums: no-verdict, build and abandoned records.** They `continue` before the call block. Consistent.
- **`runReport` row output.** Both keys are always emitted, with 0 when nothing was set. Correct.
- **`RunRecord.SkippedRerun` JSON.** It is a pointer with `omitempty`, so an absent key decodes to nil. Correct.

**Findings**

1. **MEDIUM, design.** At `internal/gatecli/farmroute.go:800`, a local run of moved tests that times out or is killed before its package closes records `SkippedRerun{Tests:0, Binaries:0}`, although a test binary started and ran.
   - Cause: `Binaries` takes `len(again.record.Launches)`, and `goJSONCounter.Launches` leaves out a package that "never closed" (`internal/gatecli/counters.go:331,338`). `Tests` takes `Passed+Failed`, which leaves out a test with a run event and no ending (`counters.go:637-642`).
   - Effect: the cost that was spent goes unrecorded. This contradicts the `Binaries` doc, "one per package whose binary ran" (`internal/gateslot/runlog.go` SkippedRerun type).
   - Fix: derive `Binaries` from the packages that sent a start event and were not cached or without test files. Derive `Tests` from the run events (`Discovered`), or document the narrower meaning.
2. **LOW, design.** At `internal/gatecli/farmroute.go:800`, a moved test that skips here again counts 0 in `SkippedRerun.Tests` although it ran up to its skip (fixture `{Tests:0, Binaries:1}`, farmroute_integration_linux_test.go:313). The goal asks for the rerun's "tests run". `again.record.Discovered` (run events, counters.go:638) is the count of tests run.
3. **LOW, design.** At `internal/gatecli/farmroute.go:800`, a cached local run gives `Tests` at least 1 with `Binaries` 0. The replayed passes count in `Passed`, while `observePackage` marks the package `noBinary` on `(cached)` (counters.go:603-604). The record then claims tests ran when no binary started, which is possible on a tier whose test-cache flag allows caching (tierrun.go:288-296).

**Tool calls**

- grep for `attempter`, `attempt` and retry paths in gatecli: to settle whether the local run has an internal retry. The manifest lacked `attempter` and `retryTier`.
- grep for `count=1` and `GOFLAGS` in gatecli: to settle whether a local run can return a cached result. The manifest lacked the test-cache flag handling.

No throwaway repositories were created.
