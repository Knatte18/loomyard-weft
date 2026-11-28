---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/green.go#subtract
    summary: A tier or guard step carried through package entries under the go scoper names no earlier run, so no reused_from and no stderr line, against the entry's "reports it as reused, naming the earlier run"
    fix: "In internal/gatecli/green.go, make greenRecord.covered also return the Run of every package entry it unions (for example a third result, runs []string, appended in entry order, \"\" kept for an entry with no Run). In subtract, when the case len(remainder) == 0 drops the invocation, append those runs to plan.reusedFrom, the same way the whole-entry branch appends whole.Run. Update the subtract table row \"a package entry naming every target carries under the go scoper\" in internal/gatecli/green_test.go to set Run on its entry and assert wantReused names that run, and keep the covered table's call site compiling. This also covers carried guard steps, since recordPass always writes a guard step's pass as a package entry (case run.guardStep)."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/green.go:277
    summary: "New comments name the config key gate.gates.<key>.reuse by its bare field name, which PATTERN-config-key-names forbids"
    fix: "In internal/gatecli/green.go, rewrite the greenRun.noReuse field comment (\"a call whose gate key sets reuse to false\") and the openGreen doc comment line (\"a key that sets reuse to false carries nothing\") to name the key in full as `gate.gates.<key>.reuse`, the form internal/gatecli/doc.go already uses for the same key."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/report.go#runReport
    summary: A tier the record held green in part writes an ordinary run record and counts as a tier run, so lym gate report does not count it apart, and the change description's claim that the carried column now counts every reused tier is false
    fix: "In internal/gatecli/run.go runGreenAware, when plan.carried is non-empty or plan.reusedFrom is non-empty but invocations remain, mark the run record of the remainder as partly reused: set ReusedFrom on it with the runs of the entries subtract took out (the runs F1's change returns from covered, plus any whole-entry and inert-carry runs). In internal/gatecli/report.go runReport, count a record that is not Carried but has a non-empty ReusedFrom in a new row key such as partly_carried, and say so in the runReport doc comment. Add a report_test.go row for such a record. Then correct the claim in _lym/landing/summary.md under Design decisions."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/green.go#openGreen
    summary: "The entry says any untracked file a test could read takes no reuse, but the clean check is git status --porcelain, which omits ignored files; the diff builds nothing for this and the change description narrows the point to non-ignored files with no recorded amendment"
    fix: "The run's parent must choose. Either accept the gap, which internal/gatecli/doc.go already states as a bound (ignored files are outside the carry), and file it as a board note, leaving the code unchanged. Or build the check: in openGreen and stillGreen, also list ignored files (git status --porcelain -z --ignored, through gitexec) under the tier run directories and refuse the record when any is present outside the gate's own never-tracked directories; unverified which ignored paths a hub always holds (such as .lym and .scratch), which decides whether that check would ever allow reuse."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/green_test.go#TestGreenRecord
    summary: No test checks the run an inert-history carry names, neither the reused_from entry subtract adds nor the Run recordInertCarried copies onto the new whole entry
    fix: "Add a row to the existing inert-carry case in internal/gatecli/scopes_integration_test.go (the cases that assert the every-changed-file-is-inert line): after the carried second call, assert the carried run record's ReusedFrom equals the first call's run log (read with summaryLogPath and runRecordOf, as test_integration_test.go does), and that readGreen of the green record holds a whole entry for the new tree whose Run is that same log."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/run.go#report
    summary: "When the run record write fails, writeRecord returns the sentinel (not written), report puts it in runEnd.log, and recordPass stores it as the entry's Run, so a later carry reports \"(not written)\" as a log path"
    fix: "In internal/gatecli/run.go, name the sentinel writeRecord returns as one constant, and in report set runEnd.log to \"\" when logPath equals it, so recordPass stores an empty Run, which subtract and reusedLine already treat as a run whose log the record does not name."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/green.go#recordPass
    summary: A whole entry made from carried packages plus a passed remainder, and a package entry merged in with, keep only the newest run's log, so a later reuse names one run while several runs make up the coverage
    fix: "Change greenEntry.Run in internal/gatecli/green.go to a list, Runs []string with json key runs, holding every run whose pass the entry stands on. recordPass sets it to the remainder's log plus the runs of the carried packages' entries (from F1's covered change); greenRecord.with unions the runs when it merges same-key package entries; recordInertCarried copies the ancestor's runs. subtract appends all of them to reusedFrom; reusedLine already drops repeats. Keep reading the old single run key on entries written before."
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/green.go#carriesOverInert
    summary: "The entry says Finalize's post-merge gate and the batch gate reuse only an exact match, yet the inert-history carry still reuses an ancestor's pass on another tree for every key when gate.inert_paths is set"
    fix: "The run's parent must choose. Either accept the inert carry for those gates, since gate.inert_paths names files no test reads, and file it as a board note, leaving the code unchanged. Or make carriesOverInert return false for a greenRun whose call is the Finalize or batch gate, by passing the gate key into openGreen's greenRun and comparing it with the named key constants gateslot holds; unverified which key constant names Finalize's post-merge gate in every run kind."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-slot.md:35
    summary: "Two new Gate carry sentences overstate the code: a tier carried through package entries names no run (F1), and recordInertCarried writes a whole entry for a tree no run passed on, so not only a pass is written"
    fix: "In pattern/PATTERN-gate-slot.md under Gate carry, keep \"A skipped tier names the earlier run it reuses\" once F1 lands, and change \"only a pass is written to it\" to say the record holds only passes, plus the entries an inert-only carry writes for the tree it carried to."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/tiers.go#GateKey
    summary: "The GateKey type comment and the gateslot package doc's list of what a gate key may hold leave out the new reuse field"
    fix: "In internal/gateslot/tiers.go, extend the GateKey doc comment (\"the tiers a site runs, the scope its call runs them over, and its lints\") to name whether its call may reuse an earlier pass. In internal/gateslot/doc.go, at the lines that list what a gates key may hold (lints, and fixer on the card key), add `gate.gates.<key>.reuse` and what false does."
---

### [BLOCKING] A tier carried through package entries names no earlier run

**Location:** `internal/gatecli/green.go#subtract`, the `case len(remainder) == 0:` branch, with `greenRecord.covered`.

**Issue:** `covered` returns only the union of the packages of matching package entries, never their `Run`.
When that union empties an invocation under the go scoper, `subtract` drops the invocation and appends nothing to `plan.reusedFrom`.
`reportCarried` then writes a carried record with no `reused_from`, and its `len(reusedFrom) > 0` guard prints no reuse line.
A tier with several invocations names only the ones a whole entry carried.
A guard step is always recorded as a package entry (`recordPass`, `case run.guardStep`), so every carried guard group takes this path and names nothing.
The amended entry's second Change point asks that a skipped tier be reported as reused, naming the earlier run.
The `TestGreenRecord` subtract row "a package entry naming every target carries under the go scoper" leaves `wantReused` nil, so it pins the gap rather than catching it.
Graded BLOCKING because the go scoper is this repository's own scoper and the guard step runs on every computed scope, so the entry's naming requirement fails on a common path.

### [BLOCKING] Bare config key name in new comments

**Location:** `internal/gatecli/green.go:277` and the `openGreen` doc comment at `internal/gatecli/green.go:296`.

**Issue:** `PATTERN-config-key-names` requires a config key named in a comment to appear in full as `<module>.<dotted path>`.
Both new comments say only "reuse", while `internal/gatecli/doc.go` names the same key as `gate.gates.<key>.reuse`.
The constraints section makes every violation of a listed entry BLOCKING.

### [MEDIUM] Partly reused tiers are not counted apart

**Location:** `internal/gatecli/report.go#runReport`.

**Issue:** `runReport` counts a record as carried only when `Carried` is set.
A tier the record held green in part runs its remainder and writes an ordinary record, with no `ReusedFrom`, so it counts under `tier_runs`.
The entry asks that `lym gate report` count reused tiers apart.
The change description says the `carried` column "now counts every reused tier", which the report code does not bear out for a partly reused tier.

### [MEDIUM] Ignored files a test could read do not block reuse

**Location:** `internal/gatecli/green.go#openGreen`.

**Issue:** The clean check is `verifytree.DirtyPaths`, which runs `git status --porcelain -z` and so omits ignored files.
The entry lists "any untracked file a test could read" among what takes no reuse.
`internal/gatecli/doc.go` already states ignored files as a bound outside the carry, and the change description narrows the point to "an untracked non-ignored file" with no recorded amendment.
Whether to keep that bound or build an ignored-file check is a choice for the parent, so it is filed as `decision`.

### [MEDIUM] The run an inert-history carry names is untested

**Location:** `internal/gatecli/green_test.go#TestGreenRecord`, and the inert cases of `internal/gatecli/scopes_integration_test.go`.

**Issue:** The diff threads the ancestor entry's `Run` through `carriesOverInert`, `inertCarry.run`, `plan.reusedFrom` and `recordInertCarried`.
No row sets up an inert carry and asserts either the carried record's `reused_from` or the `Run` of the whole entry written for the new tree.
A regression that dropped the ancestor's run on this path would pass every test.

### [LOW] The (not written) sentinel is stored as a log path

**Location:** `internal/gatecli/run.go#report`.

**Issue:** `writeRecord` returns the literal `"(not written)"` when its write fails.
`report` puts that in `runEnd.log`, and `recordPass` stores it as `greenEntry.Run`.
A later carry then lists `"(not written)"` in `reused_from` and prints it as the run, instead of the empty value the code already treats as a run whose log is unnamed.

### [LOW] A pass assembled from several runs names only the newest

**Location:** `internal/gatecli/green.go#recordPass`.

**Issue:** A whole entry built from carried packages plus a passed remainder stores only the remainder's log.
`greenRecord.with` keeps the newest entry's `Run` when it unions same-key package entries.
A later reuse names one run while the coverage came from several.

### [LOW] Inert-history carry reuses a different tree at the Finalize and batch gates

**Location:** `internal/gatecli/green.go#carriesOverInert`.

**Issue:** The entry says Finalize's post-merge gate reuses only when the merged tree is the one gated, and the batch gate only on an exact match.
The inert-history carry, which the diff keeps for every key and now also reports as reuse, carries an ancestor's whole pass onto another tree when `gate.inert_paths` is set.
`gate.inert_paths` defaults to empty, so a default hub never takes this path; keeping it is a choice for the parent.

### [LOW] Gate carry rule sentences overstate the code

**Location:** `pattern/PATTERN-gate-slot.md:35`.

**Issue:** "A skipped tier names the earlier run it reuses" is false while the package-entry path names nothing.
"only a pass is written to it" is false for the whole entry `recordInertCarried` writes for a tree no run passed on.

### [LOW] GateKey docs omit the reuse field

**Location:** `internal/gateslot/tiers.go#GateKey`.

**Issue:** The `GateKey` type comment still describes a key as its tiers, scope and lints.
The gateslot package doc lists what a gates key may hold, lints and the card key's fixer, but not `reuse`.

## Rejected

- `internal/gateslot/template.yaml:26` naming `reuse: false` bare (part of the affected-set lens's config-key-names finding): the template's comment block documents the keys of the `gates:` block directly below it, in the file they are written in, and its sibling lines for `lints` and `fixer` name them the same way; it names no key from elsewhere.
- Partly narrowed invocations naming no run (part of the correctness lens's F1, lower weight): the tier runs, so it is no skipped tier; the counting side is F3.
- Merge danger: the `two-way` call holds. `green.json`'s `run` key and the run record's `reused_from` are additive, an older binary's reader refuses no unknown key (`PATTERN-tolerant-records`), and both files stay in the worktree's never-tracked gate directory. An older binary reading `gate.gates.<key>.reuse: false` decodes `GateKey` without strict fields, so it ignores the key and carries as before; nothing refuses, and no data is deleted or pushed. The `gate` blast radius covers that.
- Focus entry on `runTest` reading the tree before `checkoutRoot` replaces the root: not a defect. The only caller that sets `checkoutRoot`, the dotnet red-first path, also sets `noCarry`, which makes every tier `NoCarry`, so `subtract` keeps every invocation and `recordPass` writes nothing. The landing batch gate checks its chain commit out in the leader's own worktree, so the tree `openGreen` reads is the one the tests run on, and `covered` matches only that tree.
- Focus entry on exclusions: every path that skips a tier goes through `subtract` and so `reuses`. A guard step keeps its tier number and `Tier`, a call with manual flags and no gate key still excludes a manual tier through `Tier.Manual`, and a failed or halted run never reaches `recordPass`. `reuse` is decoded by `decodeGates` and `decodeGateKey`; `Config.Gate` drops it, but `openGreen` reads `cfg.Gates` directly.
