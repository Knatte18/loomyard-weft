---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfront.go:259
    summary: A run agent's capped call no longer meets the go-hub tmux-tier refusal, because the detached runner runs it with the strand name stripped, so runAgent is false there.
    fix: "Keep the refusal effective for a capped call. Preferred: in `cappedCall` (internal/gatecli/detachfront.go:258), after the `flagShapeRefusal` check, return `frontCall{}, false` when `request.runAgent && runsTmuxTier(request) && !namesPackage(request)`. The call then runs in-process through `runTest`, where `runAgent` is true and `tmuxTierRefusal` refuses it under the go scoper. The cost is that such a call in a dotnet hub runs uncapped, the way a `--wait` call does. Alternative: have the detached runner mark a front-written `test` request as a run agent's, since `frontDecision` caps only when a strand is set, so that `runTest` in the runner sees `runAgent` true. This route is unverified: the runner's construction of its `testRequest` through `gateTree` in `detachRun.runRequest` was not read. With either route, update the comment above `cappedCall` (\"A call whose flags are malformed is never capped, so the in-process run refuses it\") so it also names the tmux-tier call. `TestTmuxTierRefusal` calls the helper directly, so whether a test of the capped path can run at tier0 is unverified."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/runplan/verifyparse.go:96
    summary: "A failure the report now shows whole, up to 80 lines, reaches VerifyFailure.Tail through capTail. capTail keeps the last 40 lines, so the tail loses the failure's opening error and first frames, and it ends with the new hidden-lines marker, which points at a log the record does not name."
    fix: "In `ReportedFailures` (internal/gateslot/runlog.go, the four-space-indented branch), skip the hidden-lines marker. Do this by naming its opening text `... ` and ` more lines of this failure;` as a gateslot constant, which `hiddenLinesLine` in internal/gatecli/failurereport.go also uses to render the line, so `ReportedFailure.Lines` holds only the failure's own output as its doc says. Then at internal/runplan/verifyparse.go:96, keep the first `failureTailMaxLines` lines of `r.Lines`, not the last, in a head-keeping helper beside `capTail`. Leave `capTail` itself alone, since `outputTail` keeps the end of raw go test output on purpose. Whether `failuretrace.Locations` and websterengine triage rely on the tail's end is unverified; neither was read."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/trx_test.go#TestReadTRXResults
    summary: "The TRX reader's keep-and-count of a long failure (internal/gatecli/trx.go:148-150) has no test. It is one of the three paths that fix the eight-line cut, which broke before, and no row fails if it keeps the wrong count or drops `dropped`."
    fix: "Add a row or assertion to `TestReadTRXResults` with a failed result whose message and stack trace hold more than `failureKeptLines` non-empty lines, for example `failureKeptLines + 3` lines built with `numberedLines` from counters_test.go, which is in the same package. Expect `lines` to equal the first `failureKeptLines` of them and `dropped` to equal the literal 3."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:53
    summary: "The change description calls the door two-way, but the diff changes what a tier's `filter` setting means: a call's --filter now replaces it instead of being ANDed with it, so a landing tier's category exclusion no longer applies to a filtered call."
    fix: "In `_lym/landing/summary.md`, under `## Merge danger`, change the line to `**Door:** one-way`. Under `## Changes` or `## Design decisions`, name the meaning change: a tier's `filter` now applies only to a call that passes no `--filter` after `--`."
---

### [BLOCKING] Capped run-agent calls bypass the tmux-tier refusal

**Location:** `internal/gatecli/detachfront.go:259`, with the refusal at `internal/gatecli/run.go:80`

**Issue:** Before this diff the tmux-tier check sat in `flagShapeRefusal`, and `cappedCall` calls that function first, so a refused call was never capped and was refused in-process.
The diff moves the check into `tmuxTierRefusal`, which only `runTest` calls, after the config loads.
A run agent's call without `--wait` is capped whenever a strand is set (`frontDecision`, `detachfront.go:286-288`).
`launchRunner` strips `agentname.StrandNameEnv` from the runner's environment (`detachfront.go:172`).
In the runner, `runAgent` comes from `os.Getenv(agentname.StrandNameEnv) != ""` (`cli.go:126`), so it is false there and `tmuxTierRefusal` returns "".
The refusal therefore never fires for the run agents' default call form, the case it exists for.
A go hub's run agent can again start every tmux test of its scope.

### [MEDIUM] The verify failure tail keeps the end of a long failure and the hidden-lines marker

**Location:** `internal/runplan/verifyparse.go:96`

**Issue:** `ReportedFailures` copies each four-space-indented report line into `Lines`, and that now includes the `... N more lines of this failure; the log named above holds them` marker.
`ParseVerifyRun` passes those lines to `capTail`, which keeps the last `failureTailMaxLines` (40) of them.
When a failure held at most eight lines, the tail held the whole failure.
Now a failure shown whole can hold up to 80 lines, and its tail drops the opening error, the got and want, or the `panic:` line with its first frames, which is what a fixer reads first.

### [MEDIUM] No test pins the TRX reader's kept and dropped lines

**Location:** `internal/gatecli/trx_test.go#TestReadTRXResults`

**Issue:** `TestCounters` pins the go-json and vstest paths of the per-failure cap, which broke before as the eight-line cut.
The TRX path (`trx.go:148-150`) changed the same way, but its test's only failure has three lines, so `dropped` stays 0 and no row would catch a wrong count.

### [MEDIUM] The merge-danger door is two-way for a change to what a config setting means

**Location:** `_lym/landing/summary.md:53`

**Issue:** `filterArgument` now drops the tier's configured `filter` whenever the call passes a `--filter`.
Before, the configured value applied to every call of the tier.
So the diff changes what an existing config setting means, a change the rubric names as a finding against a `two-way` call.
The description's design decisions describe the new behaviour but do not call it a meaning change, and the door line still reads `two-way`.

## Rejected

- code-scope LOW, a caller filter of any kind replaces the tier filter: the goal opens with "select one test of any tier, an `[Explicit]` test included", the entry offers its narrower wording only as a suggestion, and the docs state the general rule ("A `--filter` among the words after `--` replaces the tier's `filter`") accurately; the meaning change is covered by F4.
- code-affected-set LOW, `docs/overview.md:1009` says "first lines": a failure still shows its first lines, all kept or the first eight, so the sentence stays true.
- code-correctness NIT, MB figures truncated separately can add up to 1 MB under the total: an off-by-one-megabyte rounding in a diagnostic line changes no decision a reader makes from it.
