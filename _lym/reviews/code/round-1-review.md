---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmroute.go:800
    origin: lens:code-correctness
    summary: skipped_rerun leaves out cost the local run spent, because a binary killed by a timeout or the gate's guard never closes its package and so gets no launch, and a test that skips here or never ends has no pass or fail
    fix: "In runSkippedHere (internal/gatecli/farmroute.go:800), set Tests from again.record.Discovered, which goJSONCounter fills from run events (counters.go:637-638), so it counts every test that started, including one that skips here or is killed. For Binaries, stop using len(again.record.Launches), which drops a package that never closed (counters.go:338). Add a goJSONCounter method that counts the packages with a start event and no noBinary mark, whether or not they closed. Carry its value on tierResult, filled where tierrun.go sets record.Launches (tierrun.go:504), and use it here. The counter interface (counters.go:56) needs the method on every counter; vstestCounter and junitCounter return 0, since skippedTestsRun only moves tests for a counter that selects them. Update the SkippedRerun.Tests doc in internal/gateslot/runlog.go to say tests that started. Update the fallback row 'a test moved here that skips here too keeps the pass from being carried' (farmroute_integration_linux_test.go:313) to want Tests 1. Unverified: that the timeout or kill path can be driven through the scripted-farm fixture, so no new row is asked for."
  - id: F2
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:20
    origin: lens:code-affected-set
    summary: the change description says the report's help text names the new fields, but commit 64705aef5 removed that line and the lym gate report help now names neither skipped_rerun_tests nor skipped_rerun_binaries
    fix: "Either name the two keys in the existing calls sentence of reportCmd's Long text (internal/gatecli/report.go:54) within the Long byte cap, for example by changing 'slug, gate key, start and test counts by call_id' to 'slug, gate key, start, test counts and skipped_rerun_tests and _binaries by call_id', and keep summary.md:20 as it is. Or drop 'the report's help text' from the list at _lym/landing/summary.md:20. Unverified: the remaining room under the Long byte cap; if the first choice does not fit, take the second."
  - id: F3
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:800
    origin: lens:code-correctness
    summary: a cached local run records SkippedRerun with Tests of 1 or more and Binaries 0, so it claims tests ran with no binary started
    fix: "In runSkippedHere, count no tests for a package the local run reported as (cached): take Tests from the started-tests count of packages that the new started-binaries method of F1 counts, or set Tests to 0 when that count is 0. Unverified: whether any tier's command lets a local run of moved tests hit the test cache (the lens cited tierrun.go:288-296 for the test-cache flag; the handler did not read it)."
---

### [MEDIUM] skipped_rerun leaves out the cost of a local run that is killed or whose tests skip again

**Location:** `internal/gatecli/farmroute.go:800`

**Issue:** `Binaries` is `len(again.record.Launches)`, and `goJSONCounter.Launches` leaves out a package that never closed (`internal/gatecli/counters.go:331-342`).
`Tests` is `Passed + Failed`, which leaves out a test that sent a run event and then skipped or never ended (`counters.go:637-645`).
So a local run that times out or that the gate's guard kills records `{Tests: 0, Binaries: 0}`, although a binary started and ran.
A moved test that skips here again records no test, although it ran up to its skip (`farmroute_integration_linux_test.go:313`).
The board entry asks for the rerun's tests run and test binaries started.
The `Binaries` doc in `internal/gateslot/runlog.go` says one per package whose binary ran, which the killed case contradicts.
The focus asked whether cost that was spent can go unrecorded: it can, on these paths.
The paths where nothing ran, no local slots, a refused start and a failed build, leave the field nil as its doc says, and the build's own record holds that cost.

### [LOW] The report help text does not name the new fields, though the change description says it does

**Location:** `_lym/landing/summary.md:20`

**Issue:** Commit 64705aef5 removed the one Long-text sentence of `lym gate report` that named `skipped_rerun_tests` and `skipped_rerun_binaries`, to keep the help within its byte cap.
The calls sentence at `internal/gatecli/report.go:54` still names only slug, gate key, start and test counts.
`_lym/landing/summary.md:20` still lists the report's help text among the places that name the new fields.

### [LOW] A cached local run counts tests with no binary

**Location:** `internal/gatecli/farmroute.go:800`

**Issue:** A cached package replays its pass events, which count in `Passed`, while `observePackage` marks it `noBinary` on `(cached)` (`internal/gatecli/counters.go:603-604`) and `Launches` leaves it out.
The record then says tests ran with no binary started, and a cached replay spends none of the cost the field is meant to measure.

## Rejected

- Merge danger two-way while the diff adds a key to the run record: the key is additive and `omitempty`, and run records decode tolerantly (PATTERN-tolerant-records), so a revert leaves only a key older code ignores; the door stays two-way.
- The report's per-call sums: `skipped_rerun` is summed under the same gate as `passed` and the other counts, so a replaced first attempt adds nothing, carried and partly carried tiers count, and no-verdict, build and abandoned records add nothing (`report.go:281-343`); `TestGateReport` pins the replaced-attempt and guard-step cases.
- Tiers that rerun whole: their local rerun writes its own Rerun record, and `docs/gate-farm.md`, `doc.go`, `farmdoc.go` and the code agree that `skipped_rerun` covers only the run of moved tests.
- The changed fallback fixtures: the start event and event times only let the counter read a launch; each row still asserts its outcome and failed count, and the no-local-slots row asserts a nil `skipped_rerun` through the zero `wantSkippedRerun`.
