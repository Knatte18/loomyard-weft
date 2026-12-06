---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "The report's preamble and the index entry now both read `open; ` followed by what the change did to `internal/beamcli`. The folded YAML scalar renders the same text as the index line."
  - id: F2
    status: open
    answer: "The fold is done. Five landing tests are subtests over one `landingHub` rig, the two orch-mail tests are subtests over one `orchMailHub` rig, and `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` keeps its own rig for a reason the fix allowed. The re-measure is still open. The fixer said a raw go test is refused and the gate reuses a pass, but `lym gate test --help` lists `--no-carry` and `--host local`, and the record's own measurement command uses both. The two final tier1 rows came from farm runs without `-count=1 -v`."
  - id: F3
    status: open
    answer: "The parent ruled it in scope. No code moved to tier0, and the summary still waives it on the writer's own claim."
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: scope
    location: internal/beamcli/dobbydeps_integration_test.go:728
    summary: "The fold is done, but the final tier1 rows in _lym/landing/summary.md#Measurements were measured on farm host septim without -count=1 -v. The summary says they ran locally with -count=1 -v. The record requires `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`, two runs per tier on the final commit."
    fix: "Leave the test code as it is. On HEAD, run `lym gate test --wait --no-carry --host local --tier 1 ./internal/beamcli -- -count=1 -v` twice, one run at a time in the foreground. In _lym/landing/summary.md#Measurements, replace the two `tier1 | final` rows with those runs. Give each run's go test figure (the package's elapsed seconds in the gate's run record or the `ok` line) and its wall figure, never `not taken`. Delete the two sentences that excuse the old rows: the one saying the final rows are farm-side gate walls and the base rows come from an earlier method, and the one saying the gate reuses a pass of an unchanged tree. The base rows already used this command locally (run records 20261206T143138Z-tier1-2098766 and 20261206T143209Z-tier1-2106361 under _bolt/.lym/gate/runs), so the two sets become comparable. Restate the 10 s target sentence from the new figures. If the new runs do not show a cut against base, reword the outcome text that says tier1 time `was cut`: the `outcome:` in docs/research/speed/test-time-remeasure-2026-12-06/report.md and the index line at docs/research/README.md:453, keeping both identical and opening with `open;`. The tier0 final rows can stay: they were local `-count=1 -v` runs, and no tier0 test or production file changed after them."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: scope
    location: "_lym/landing/summary.md#Design decisions"
    summary: The Goal asks to move the package's decisions into code that does no I/O and to test them as tier0 table rows. That is still not built. The parent ruled it in scope, and the summary still waives it on the writer's own claim that most decisions already sit behind tier0 seams.
    fix: "Build it, or have the parent accept the waiver. To build it: in internal/beamcli, name each decision that the remaining tier1 tests drive and no tier0 table row covers. Move each into an I/O-free function in internal/beamcli, add it as rows to the package's tier0 table test, and drop the tier1 assertions those rows now hold. Then replace the summary's 'The tier0 layer was left as it is' bullet with a list of the moved decisions. Unverified: which decisions those are. The summary says only 'most' are covered and names none outside, and this review did not inventory the tier0 tables. If the parent accepts the waiver instead, the code stays as it is and the bullet stands."
---

### [BLOCKING] The final tier1 measurements were taken on the farm, not with the command the record requires

**Location:** `internal/beamcli/dobbydeps_integration_test.go:728`. The fix site is `_lym/landing/summary.md#Measurements`.

**Issue:** The structural half of the prior F2 is done.
`TestHubDobbyDeps_LandingSeamsOverOneRig` builds one `landingHub` rig and runs five former tests as ordered subtests.
`TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` builds one `orchMailHub` rig and runs both orch-mail tests over it.
I compared every assertion with the removed tests, and all are kept.
In the second orch-mail subtest, `postedMails(...)[postedBefore:]` checks exactly the mails the old standalone test checked.
I checked the ordering constraints against the code, and the subtests pass in the order given:
- the first subtest sees an unflagged beam;
- after the first subtest marks the beam ready, `MarkReadyCommitsAnUncommittedFlaggedRecord` overwrites the committed record, so the record is still uncommitted when `markReady` runs;
- no subtest before the landing-record and land-notice subtests writes a landing record or a worktree-layer setting.

The re-measure that F2 also asked for was not done.
The gate's run records under `_bolt/.lym/gate/runs` for slug `ts-beamcli` show what happened.
The two rows labelled `final`, 8.9 s and 23.6 s, are runs 20261206T144556Z-tier1-2565333 and 20261206T144739Z-tier1-2673365.
Both ran on host `septim` with the command `go test -json './internal/beamcli'`, without `-count=1` or `-v`.
The base rows are local runs of `go test -json './internal/beamcli' '-count=1' '-v'`.
The summary says "Each run is `-count=1 -v` on the local host", which is false for the final rows.
It says their go test time was "not taken", but the records hold it: 4.37 s and 12.62 s.
It blames the mismatch on an "earlier method" and on the gate reusing a pass.
`lym gate test --help` lists `--no-carry` and `--host local` for exactly this case, and the record names both.
The improvement claim, and the study outcome's "was cut", therefore compare local base runs with farm final runs, and the summary does not name that difference.

### [MEDIUM] The tier0 rewrite the Goal asks for is still not built

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** The record's How opens with "Move the package's decisions into code that does no I/O and test them as table rows at tier0."
The parent ruled the prior F3 in scope, but the fixer gave it no disposition.
The diff still changes no production decision code, apart from `stepAutonomy` taking its directory and environment as parameters.
The summary's only support for the waiver is its own claim that "most" decisions sit behind tier0 seams.

## Rejected

- Study preamble (focus 1): both `outcome` texts open with `open;`, say what the change did to `internal/beamcli`, and match. No defect beyond the measurement basis named in the BLOCKING finding.
- `TestMain` clears `LYM_STRAND_NAME` once. No test in the package sets it, and `os.Unsetenv` gives the same empty `os.Getenv` the old `t.Setenv(..., "")` gave, so the three tests can run in parallel.
- `stepAutonomy(dir, lymBinary, env)`: a nil `env` leaves `exec.Cmd.Env` nil, so the child inherits the verb's environment as before, and the verb resolves `lymcwd.Getwd` itself.
- Removing the one-second sleep from the re-exec poll leaves `waitUntil`'s 50 ms interval, as the summary says.
- The summary lists five serial tests, which matches the tier1 tests in the package that lack `t.Parallel`.
- The summary's line "each leaves the rig in the state the next reads" misdescribes the landing subtests, whose constraints are that earlier state is absent. This is not raised: an incremental round raises only BLOCKING findings on changed hunks.

## Focus departures

- "The tier0 waiver is the parent's ruling and no focus entry asks the reviewer to settle it." The prior-findings section marks F3 as ruled in scope by the parent, and its rules require such a finding to stay open and be carried until the code does what it asks. The rubric's rules bind over the focus note, so F3 is carried as F2 at its prior severity, with class `scope` in place of `decision`, as the ruled-in-scope rule requires.
