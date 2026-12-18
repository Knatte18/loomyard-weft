---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/ratchet.go#confirmed
    summary: A CPU rise whose re-run ran on another machine still stands as a cost finding without the re-run being judged, so the Goal's "stop only when the re-run is also over" is not met there, although the change description says that point was already in place.
    fix: "In `confirmed` (internal/gatecli/ratchet.go), replace the branch `if rise.Measure == cpuMeasure && rerun.host != overrun.Host { rises = append(rises, rise); continue }` so that it keeps the CPU rise standing only when the re-run host holds no CPU baseline of the package. Read that with `baseline, found := e.ratchet.baselineOf(e.costBaselines(), overrun.Package, run.number)` and `_, onHost := baseline.CPUSeconds[rerun.host]`; when `found && onHost`, fall through to the existing `secondRises` lookup, which `e.ratchet.overruns(..., rerun.host, one)` already judged against that host's baseline, so a re-run within it drops the rise. Update the `confirmed` doc line \"A re-run on another machine leaves the CPU time standing\" to say it does so only when that machine holds no CPU baseline of the package, and update budgetdoc.go's matching line. Add one row to `TestBudgetJudgment` (internal/gatecli/budget_test.go) whose re-run reports another host with a seeded CPU baseline there and comes in within it, and want no cost finding. Unverified: whether the test's `rerunCosted` helper can set the re-run's host; if it cannot, extend it in the test file."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:361
    summary: The repository's rule document still says a touched package's CPU time past `gate.package_cpu_factor` in both runs fails the call, with no word of the new loaded-host exception the diff adds.
    fix: "In pattern/PATTERN-test-speed.md, under `## A package holds to its cost baseline`, after the bullet that opens \"A package the change touches that rises past its baseline runs once more,\", add a bullet: \"A CPU time still past its allowance in a re-run on the gate's own machine confirms nothing when other work kept half that machine's CPU time busy around the re-run; it passes with a notice, the run record keeps it apart, and the run's pass is not carried.\" Leave PATTERN.md's entry line as it is."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/budget.go#touchedDirs
    summary: "A change that edits only a package's testdata fixtures makes the budget line say `tests changed: none` and the stop say the change edits no test file of the package, which is the case the clause exists to tell apart from host load."
    fix: "In `touchedDirs` (internal/gatecli/budget.go), mark `e.touchedTests[dir]` also when a slash-separated segment of the path's directory is one of `e.cfg.Languages.FixtureDirsOf(langtable.ScopeGoPackages)`, beside the existing `IsAnyTestFile(path)` check; read the fixture dirs once before the loop. Update the doc lines that define a test file, in budgetdoc.go (\"A test file is one the test-file patterns of the hub's language table name.\"), `testsChangedOf`'s and `touchedDirs`' docs, to name the table's fixture directories too. Correct the change description's `tests changed:` bullet the same way. Unverified: that the Go row's `fixture_dirs: [testdata]` (internal/langtable/languages.yaml:12) is what `FixtureDirsOf(langtable.ScopeGoPackages)` returns on a Go hub; confirm the row's scope kind before relying on it."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:8
    summary: The shipped `package_cpu_factor` comment says a CPU rise past the factor fails a call that touches the package, leaving out the loaded-host exception the diff adds.
    fix: "In internal/gateslot/template.yaml line 8, extend the `package_cpu_factor` comment after \"before lym gate test fails a call that touches it\" with \", unless its re-run on the same machine repeats the rise while other work keeps half that machine's CPU time busy, which passes with a notice\", keeping the line's existing `; 0 turns the CPU check off` ending."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The change description claims the archived logs show the remaining stops had CPU rises that persisted in a re-run on a busy host, but quotes no busy-share figure, and at the base a cost-only re-run recorded no busy share at all.
    fix: "In _lym/landing/summary.md, `## Design decisions`, second bullet, replace the sentence \"The archived logs show the remaining stops on touched packages whose CPU rise persisted in a re-run on a busy host.\" with a statement of the rule as a judgment, such as \"The remaining stops are on touched packages whose CPU rise persisted in a re-run; the loaded-host rule skips such a rise when the re-run host was busy.\", unless you can quote the busy-share figures from those logs with the log paths they come from."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/ratchet.go#checkCosts
    summary: When a loaded CPU rise sits beside a count rise the re-run cleared, the cleared count rise appears on no stderr or log line, since the within-notice is skipped whenever `loaded` is non-empty.
    fix: "In `checkCosts` (internal/gatecli/ratchet.go), replace the `if len(loaded) == 0` guard around the \"its re-run came in within it, so it passes\" notice with a computation of the rises of `overrun.Rises` that appear in neither `finding.Rises` nor `loaded` (matched by `Measure`), and print that notice with `gateslot.RisesText` of those cleared rises whenever they are non-empty, whether or not `finding.Rises` is empty."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/budgetrecord.go#riseDecimals
    summary: A small non-whole baseline can print as zero, such as a CPU baseline of 0.03 with a 1.03 allowance and 1.5 measured, which renders `a baseline of 0.0 allows`.
    fix: "In `riseDecimals` (internal/gateslot/budgetrecord.go), add to the loop's condition that a non-whole baseline does not read as zero at those digits: `(isWhole(rise.Baseline) || strings.Trim(rounded(rise.Baseline), \"0.\") != \"\")`, and say so in its doc. Add a row to `TestRisesText` with Baseline 0.03, Allowed 1.03, Measured 1.5, wanting `CPU seconds 1.50, 0.47 past the 1.03 a baseline of 0.03 allows`."
---

### [MEDIUM] A CPU rise re-run on another machine stands unjudged

**Location:** `internal/gatecli/ratchet.go:192`

**Issue:** `confirmed` keeps a CPU rise whenever `rerun.host != overrun.Host`, although `e.ratchet.overruns(..., rerun.host, one)` at `ratchet.go:185` has already judged the re-run against that host's own CPU baseline when one exists.
A farm-placed run whose re-run lands elsewhere, or the reverse, therefore stops on a CPU rise the re-run never confirmed.
The Goal asks to "stop only when the re-run is also over".
The change description says this point was already in place, which holds only for a re-run on the same machine.

### [MEDIUM] PATTERN-test-speed's cost rule is stale

**Location:** `pattern/PATTERN-test-speed.md:361`

**Issue:** The background states that CPU time past `gate.package_cpu_factor` in both runs fails the call.
After this diff, the same rise repeated on a loaded host passes unconfirmed (`ratchet.go:201-204`).
The time-budget section of the same file, at lines 322-325, already states the equivalent rule for wall time, so the cost section now contradicts the code.

### [MEDIUM] Testdata edits read as "no test file" in the stop

**Location:** `internal/gatecli/budget.go:518`

**Issue:** `owningPackageDir` lifts a `testdata` path to its package, so the package counts as touched.
`IsAnyTestFile` matches only the test-file patterns, so `touchedTests` stays unset.
The budget line then says `tests changed: none`, and `BudgetStop` (`internal/verifytree/verify.go:184`) says the change edits no test file of the package, even though the change edited that package's test fixtures.

### [LOW] The `package_cpu_factor` comment misses the loaded-host exception

**Location:** `internal/gateslot/template.yaml:8`

**Issue:** The shipped key comment describes a CPU rise as always failing a touched call, which the diff no longer does on a loaded host.

### [LOW] The change description's archived-logs claim has no figures

**Location:** `_lym/landing/summary.md`

**Issue:** The claim that the archived logs show CPU rises persisting in a re-run on a busy host is offered as evidence that the loaded-host rule meets the Goal's tolerance point.
It quotes no busy share.
At the base, `HostBusyShare` was recorded only on time notices (`budget.go:157-159`), so a cost-only re-run's log could not show the host's load.

### [LOW] A cleared count rise goes unreported beside a loaded CPU rise

**Location:** `internal/gatecli/ratchet.go:253`

**Issue:** Before the diff, the within-notice listed every rise of an overrun the re-run cleared.
Now, when one CPU rise is loaded and a count rise was cleared, only `RisesText(loaded)` prints, so the count rise is lost from both stderr and the log.

### [LOW] A small baseline can print as zero

**Location:** `internal/gateslot/budgetrecord.go:83`

**Issue:** `riseDecimals` picks the decimals from the measured value, the allowance and the margin, but not the baseline.
A CPU baseline below 0.05 beside a floor-driven allowance prints `a baseline of 0.0`.

## Rejected

- Merge-danger `two-way` call against the new `cost_unconfirmed` key and budget-line clause: both are additive. An older binary's `FindBudgetFindings` still reads `other failures: none` from a new line, and the key is `omitempty` under tolerant readers. A revert leaves only keys that readers ignore, so the door is two-way.
- Test-economy objection to the whole-figure and two-rise rows of `TestRisesText`: they are rows of the one table test that pins the decimal fix, not tests of their own. The fix's regression row is the 3.46/3.45 case the Goal quotes.

## Focus notes

All five focus entries were driven.
On the third entry, the budget line format and `RisesText`: every producer routes through `gateslot.BudgetLine` or `gateslot.RisesText`, and every stop composer embeds `BudgetStop()` whole. Old-format fixtures still parse, and no doc or stencil quotes the old wording, so nothing was missed beyond F2 and F4.
On the first entry, `foldPackage` keeps the lower CPU time, so a pass kept from a loaded host cannot raise a baseline. A loaded CPU rise beside a standing count rise fails the run on the count alone, and the record lists the CPU rise as unconfirmed.
On the fifth entry, `riseDecimals` keeps the measured value, the allowance and the margin apart in every case traced; F7 covers the baseline.
