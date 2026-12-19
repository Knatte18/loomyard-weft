---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go:514
    summary: A whole-tree run whose --gate key holds back any //lym:only test records no slowest_tests, because wholeSlowestTests judges run.args, which carry the gate's own -skip, so finalize calls on this repository list no slowest test
    fix: "In finishTierRun (internal/gatecli/tierrun.go:514), judge the filter and cost words on the call's own words, request.args, never run.args, and give no slowest tests to a guard step or to a run that skipped watched tests beside the held ones, as addMeasurement in ratchet.go does: set record.SlowestTests = wholeSlowestTests(times, request.args) only when !run.guardStep && len(run.skip) <= len(run.held). Keep wholeSlowestTests' signature; update its doc comment in budget.go, the SlowestTests field doc in internal/gateslot/runlog.go and the two lines in internal/gatecli/countersdoc.go so they say a run that skips watched tests, or a guard step, keeps none, while held //lym:only tests do not stop the record. Correct the change description's claim that this is the same rule the cost ratchet uses so it matches the code after the fix. Unverified: whether TestGateTest_PackageBudget's fixture can hold a //lym:only test under a --gate key so a row there pins the fix; if it cannot, leave the test as it is and say so in the change description."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go:514
    summary: A package with a test skipped for what the host lacks still counts as run whole, so its slowest tests omit that test, and a farm run's record then replaces an older complete list of the package
    fix: "In finishTierRun, before passing times to wholeSlowestTests, delete from a clone of times every package named by a toolSkip in counter.ToolSkips() (field pkg), as addMeasurement in internal/gatecli/ratchet.go drops them from the ratchet's whole measurements; keep the unmodified times for tierResult.packageTimes. State in the SlowestTests doc in internal/gateslot/runlog.go that a package with a test skipped for a missing tool or capability is left out."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: cpu_seconds is absent from every tier run whose record holds no package_costs (ratchet off outside a hub, copies or checkout calls, filter or cost args, guard steps, non go-json tiers), and the change description names only the filtered case, while the entry's limits ask that a missing figure be said so
    fix: "In the change description's first Design decisions bullet, list every case in which a tier_runs row carries no cpu_seconds: a call outside a hub, a copies or checkout call, a call whose words after -- filter the tests or change their cost, a guard step, a tier whose counter is not go-json, and a run in which no package printed a cost line; keep the stated reason for not recording rusage."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/report.go:143
    summary: The Long help says slowest_tests comes from the newest run of scope all, but the code also drops scope-all runs that reuse an earlier pass, which doc.go and the runReport comment state
    fix: "In the Long help of reportCmd (internal/gatecli/report.go:143), change the line to: slowest_tests gives per tier the slowest top-level tests of the newest whole-tree run that measured each package, one of scope all that reuses no earlier pass. Keep the Long text within maxLongBytes (cmd/lym/clitree_test.go), shortening another line if needed without dropping a statement doc.go does not also hold."
---

### [BLOCKING] Held //lym:only tests empty slowest_tests for whole-tree calls

**Location:** `internal/gatecli/tierrun.go:514`, with `wholeSlowestTests` at `internal/gatecli/budget.go:205`.

**Issue:** `finishTierRun` passes `run.args` to `wholeSlowestTests`.
For every listed tier with held tests, `tiers.go` (the `unionSorted(watched, request.held)` branch) sets `run.args = append(slices.Clone(request.args), watchSkipArgs(names)...)`.
`isFilterFlag` treats `-skip` as a filter (`emptytier.go` `filterFlags`), so the whole record gets no `slowest_tests`.
`gatecore.PartitionOnlyTests` holds back every `//lym:only` test whose marker does not name the call's key (`internal/gatecore/marked.go:60-61`).
This repository has such markers, for example `//lym:only upkeep`, so a `finalize` call holds tests back and its tier runs record nothing.
`slowest_tests`, the goal's first point, then stays empty for the main whole-tree call.
The cost ratchet decides "whole" on `request.args` (`ratchet.go:81-82`) and lets a held-only skip count as whole (`addMeasurement`, `len(run.skip) > len(run.held)`).
`emptyTierFailure` also reads the call's own words on purpose.
So the summary's claim that this is "the same rule the cost ratchet uses" is false, and so are the docs in `runlog.go` and `countersdoc.go`, which name only the words after `--`.

### [MEDIUM] Packages with a tool-skipped test count as run whole

**Location:** `internal/gatecli/tierrun.go:514` (the filter belongs before the call to `wholeSlowestTests`, `budget.go:211`).

**Issue:** A test skipped because the host lacks a program or capability sends no pass event, so its package stays `measured` and not `failed`, and the record lists it as run whole.
The skipped test is often the package's slowest, such as a tmux test on a farm host without tmux.
The tests `runSkippedHere` reruns locally are not merged back in.
Because the report keeps the newest run per package and tier across hosts, such a farm record replaces an older complete list.
`addMeasurement` drops exactly these packages for the same reason.

### [LOW] Missing cpu_seconds cases not stated in the change description

**Location:** `_lym/landing/summary.md`.

**Issue:** `cpu_seconds` comes only from `package_costs`, which `checkCosts` writes only when the ratchet is on (`ratchet.go:81-82`) and the run is no guard step.
The entry's limits say that where a run record lacks a figure, the figure is recorded at the tier run and the change description says so.
The description says so only for the filtered case.
The goal's own use case, a whole-tree call inside a hub, does carry it, which keeps this LOW.

### [LOW] Long help leaves out the reused-pass exclusion of slowest_tests

**Location:** `internal/gatecli/report.go:143`.

**Issue:** The help reads "the newest run of scope all that measured each package", but `runReport` also requires `len(record.ReusedFrom) == 0` (report.go:320).
An operator reading only the help would expect a partly carried scope-all run to count.

## Rejected

- Lens code-affected-set finding 1 (docs name only the caller's words): the same defect as F1, whose fix updates those docs, so it is merged into F1.
- Merge danger door `two-way`: the diff adds the `omitempty` `slowest_tests` key to the run record, which an older binary ignores under PATTERN-tolerant-records, and adds report keys; a revert leaves nothing unreadable. The `gatecli` blast radius covers what can break, since the `gateslot` change is the type alone.
- Tooling names in the research index and preamble: the index already names landings by slug (for example `lang-rust-row`), and the rule's own list does not name a landing's slug used as the study's history.
- The report test rows do not pin the ReusedFrom rule, the cap of 20, filter or cost args, or a failed package: under the test-economy rule a missing row for a single case is no finding unless it broke before or guards something critical, and none of these does.
- Research doc claim: finding 1 asks that the report list each run's tier, host, wall and CPU seconds, and `tier_runs` does; the outcome lines are accurate and keep `status: open`, as PATTERN-research-preamble requires.
