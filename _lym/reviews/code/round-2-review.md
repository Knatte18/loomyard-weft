---
verdict: BLOCKING
findings:
  - id: F12
    carries: F2
    severity: MEDIUM
    class: decision
    location: docs/gate-farm.md:253
    summary: The entry's first idea, that the farm sends uv and node to a Go hub's tiers without a hand install, is still only documented; this hub's gate.farm.toolchains lists only dotnet
    fix: "Defer to the run's parent; no change to the target is asked of the fixer. The two choices: accept the gap, as the arbiter's ruling arbiter-r1-1e9e5f in the record's Rulings section already does (\"the documented route ... is this run's deliverable for the entry's first idea\", follow-up board note farm-uv-go-tiers-followup-1e9e5f); or have the hub orch or the operator apply `lym config gate --set farm.toolchains=[dotnet,python,typescript]` from the prime worktree and then run `lym gate farm pair`. gate.farm.toolchains is hub-wide config, which a task session may not write."
  - id: F13
    severity: BLOCKING
    class: design
    location: internal/gatecli/run.go#report
    summary: "run.go grows from 999 lines at the merge base to 1004, past PATTERN-file-length's 1000-line cap, and cmd/lym/filelength_test.go's ratchet does not list it"
    fix: "Bring internal/gatecli/run.go from 1004 lines to at most 1000, with no ratchet entry. Verified candidates, together 999 lines: (1) in report (run.go:817-823), replace the five lines `host := record.Host` / `if result.toolSkipsHere {` / `host = \"\"` / `}` / `printLine(...toolSkipLine(runLabel(run), host, ...))` with one line `printLine(e.request.stderr, toolSkipLine(runLabel(run), result.toolSkipHost(), record.ExitCode, result.toolSkips))`, and add to internal/gatecli/farmroute.go (766 lines, package gatecli) a method `func (r tierResult) toolSkipHost() string` that returns \"\" when r.toolSkipsHere is set and r.record.Host otherwise, with the doc comment `// toolSkipHost returns the farm machine r's tool skips skipped on, empty when they skipped on this machine.`; report's record copies result.record's Host unchanged, so the line names the same machine (-4). (2) Rejoin runEnd.toolSkipped's two-line doc comment (run.go:327-328) as one line under 120 characters: `// toolSkipped is set when a test of the run skipped for what its host lacks, so its pass is not carried.` (-1)."
  - id: F14
    severity: BLOCKING
    class: design
    location: internal/gatecli/tierrun.go#tierResult
    summary: "tierrun.go grows from 1064 lines at the merge base to 1068, past its entry of 1064 in cmd/lym/filelength_test.go's ratchet, which PATTERN-file-length says may only shrink"
    fix: "Bring internal/gatecli/tierrun.go from 1068 lines to at most 1064, leaving its ratchet entry at 1064 (or lowering it to the new count if the file ends shorter). Verified candidates in the tierResult struct, together 1064 lines: (1) replace the two fields at tierrun.go:87-90 with one declaration `toolSkipsHere, failedHere bool` under the one-line comment `// toolSkipsHere and failedHere say toolSkips skipped, or the run failed, on this machine after a farm attempt passed.` (-2); (2) join rerunWait's two-line comment (tierrun.go:76-77) into `// rerunWait is the slot wait of a rerun that took local slots of its own after a farm attempt; zero otherwise.` (-1); (3) join the last two lines of slicePressure's comment (tierrun.go:59-60) into `// Every stop of it was a slice-pressure kill; no test failed, and no package failed without its binary killed.` (-1). Each joined line stays under 120 characters of text."
prior:
  - id: F1
    status: resolved
    answer: "runSkippedHere's cause branch now fails the result for every cause, with e.buildExit after a failed build and 1 otherwise, keeps the farm's skips and sets failedHere; farmdoc.go, docs/gate-farm.md and summary.md say the tier fails when a moved test cannot run here."
  - id: F2
    status: open
    answer: "Held by the parent, and no added entry is listed this round. The arbiter's ruling arbiter-r1-1e9e5f accepts the gap; carried as F12 for the parent to close."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: "The row 'a test moved here that fails here fails the run' wants a failed last record with one failed test and a nonzero end code."
  - id: F5
    status: resolved
    answer: "fallbackCase has wantToolSkipped, runFallbackCase asserts end.toolSkipped, and rows cover a test that skips here too and one that gets no local slots."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "The success path moves the farm's skips that ran here from Skipped to Passed; the reason for leaving local launches off a record whose host is the farm holds, since report.go sums a record's launches under its host."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

# Code review, round 2

The fixes to the round-1 findings hold.
For each way the moved tests can fail to run here, the tier now gets this exit code, outcome and message.
The farm skips each time.

- **No slots or a slot refusal:** exit 1, outcome `failed`.
  The message reads `did not run on this machine: it took no slots ...`.
  The farm's skips are kept, so the report line names the farm machine, says those tests did not run, and the pass is not carried.
- **Refused build or refused start:** the same, with the cause the refusal names.
- **Failed build:** `e.buildExit`, outcome `failed`, and a line naming the build log.
- **The moved tests fail:** their exit code, outcome `failed`, failures and causes merged, and `failedHere` reports the failure as this machine's.
- **The moved tests skip again:** exit 0, the local skips replace the farm's, and `toolSkipsHere` makes the line name this machine.
  The pass is not carried.

`farmdoc.go`, `docs/gate-farm.md` and `_lym/landing/summary.md` agree with this.
The new `fallbackCases` rows would catch a moved test failing here under a farm pass (non-zero code, failed record, `Failed` 1).
They would also catch a tier with unrun tests being carried (`end.toolSkipped` asserted in the rows where the tests skip again and where no slots are free).
`skippedTestsRun` inserts the `-run` selection before the first `-args` or `--args`, so it reaches `go test`, not the test binary.
The skip wording in the upkeep stencil, `docs/gate-farm.md`, `gatecore/green.go` and `counters_test.go` now covers host capabilities wherever the code treats them alike.

The fixes did add lines to two files the file-length rule caps.

### [MEDIUM] uv and node on the farm for a Go hub remain a documented route only

**Location:** `docs/gate-farm.md:253`

**Issue:** This carries F2.
The arbiter's ruling `arbiter-r1-1e9e5f` in the record's `## Rulings` section accepts this gap, and the rubric does not raise a ruled finding again.
The format lets a held finding be resolved only by quoting an added entry the round lists, and this round lists none.
So the finding is carried for the parent to close.

### [BLOCKING] run.go passes the 1000-line cap with no ratchet entry

**Location:** `internal/gatecli/run.go#report`

**Issue:** `run.go` held 999 lines at the merge base `3c4a5e53e0bd` and holds 1004 at HEAD (`wc -l`).
The diff adds the `toolSkipsHere` host override in `report` and splits `runEnd.toolSkipped`'s comment across two lines.
`cmd/lym/filelength_test.go` lists only `internal/gatecli/tierrun.go` from this package.
PATTERN-file-length says no file joins the list, so the file must return to the cap.

### [BLOCKING] tierrun.go grows past its ratchet entry

**Location:** `internal/gatecli/tierrun.go#tierResult`

**Issue:** `tierrun.go` held 1064 lines at the merge base and holds 1068 at HEAD.
The ratchet in `cmd/lym/filelength_test.go:41` lists it at 1064.
PATTERN-file-length says a listed file may only shrink, and the guard fails a listed file past its entry.
The four added lines are the `toolSkipsHere` and `failedHere` fields with their comments.

## Rejected

- `runSkippedHere` runs the moved tests once through `rerunOnLocalSlots`, outside `retryTier`.
  So a resource shortage, runner crash or slice-pressure stop of those tests fails the tier as a code failure, with no rerun.
  `again.record.TimedOut` is not carried over either, so a timeout reads as `failed`.
  This would be a MEDIUM design finding, and an incremental round takes new findings at BLOCKING only, so it is not raised.
- In `runSkippedHere`'s failure branch, `Skipped` drops by `min(again.record.Failed, ran)` alone.
  So moved tests that passed here in a run where another moved test failed still count as skipped.
  That is display drift below BLOCKING, and F8 asked only about the success path, so it is not raised.
- The local launches left off the farm's record, F8's fixed-differently part, are accepted.
  `report.go` sums a record's launches under its host.
