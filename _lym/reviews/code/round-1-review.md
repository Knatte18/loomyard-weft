---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/stop.go#StopStrand
    summary: "Webster's recovery, verify-fixer and plan-fixer sessions that finish their work are still never recorded: no code waits on them, and StopStrand reports nothing for a running record whose output files exist, so they add no usage record and no span."
    fix: "Add a Runner method in internal/shuttleengine/stop.go, for example StopFinishedStrand(guid string) error, for a caller that starts a run, never calls Wait and has read its output itself. On a runner with a broker it does what StopStrand does. Otherwise it finds the run with FindRun and, in one updateRunState hold, moves a record that reads running and whose non-empty OutputFiles all exist (allOutputFilesExist) to OutcomeDone. When it made that move it reports the session once to the session-end hook with Outcome OutcomeDone, by giving reportStoppedSession the outcome as a parameter. It then removes the strand as StopStrand does. For any other record, and for a guid with no run record, it behaves as StopStrand. Leave StopStrand itself unchanged, since a Wait in another process may still finalize such a run and would report it a second time. Call the new method instead of StopStrand at the two places that end an unwaited session after its terminal read: awaitTerminal in internal/websterengine/recoverbatch.go (line 995) and Await in internal/gatefixer/await.go (line 135), which fix-verify and fix-plan also use. Both run before the run directory is removed. Reach it through an optional capability interface asserted on deps.Stopper, as gatefixer already does for UsageLimitHolder on deps.Starter, and fall back to StopStrand, so existing fakes keep compiling. Add the new allOutputFilesExist call site and any new Errorf return to the audited maps in internal/shuttleengine/completionsignal_enforcement_test.go. Test it by extending existing tests: a row in TestRunner_SessionEnd (internal/shuttleengine/sessionend_test.go) with a running record whose output file exists, ended through the new method, wanting one session end with outcome done and a second call reporting nothing. Unverified: how the host ends a brokered run of these kinds and whether it reports there; that code was not read, so leave the brokered branch as it is and do not claim it in the docs."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/sessionusage.go#UsageRecorder
    summary: "A sampler or PR-Review session resumed after its run directory was swept, or on another machine, has no ResumeRunDir, so resumedSessionStart (internal/shuttleengine/crashresume.go:135) gives no start and the session's end overwrites the correct first start already in its usage record."
    fix: "In UsageRecorder, before RecordSessionUsage writes, read the session's existing record from shedrun.UsageDir(l). When its Started parses as RFC 3339 and is before end.StartedAt, or end.StartedAt is zero, set end.StartedAt to it, so both the usage record and the span take the first start. The record is keyed by session id, so an existing one is always the same session. No reader of one session record exists: add one to internal/shedrun/usage.go beside ReadRunUsageRecord, reading sessionUsageFilePrefix + id + usageFileSuffix and decoding it through ParseRunUsage, with an absent file reported as not found. Log a failed read at Warn and record end as given. Add one row to TestUsageRecorder in internal/shedadapters/sessionusage_test.go that seeds a record of sess-1 with an earlier Started and expects that Started in the rewritten record."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/reportengine/costsplit.go:104
    summary: "The warning tells the reader to check the price table for every unpriced model, but Codex implements no MessagePricer, so each landed Codex model gives a standing warning that no price row can clear."
    fix: "End the message in unpricedModelWarnings with both causes, for example \"either the price table lacks the model or its engine prices no message\", in place of \"check that the price table holds the model\". Change the added sentence in the Long text of internal/reportcli/cost.go to name both causes as well, and the added line in internal/reportengine/doc.go, whose clause \"so a model the price table lacks shows up\" can stay if the other cause is named beside it. The assertion in checkRoleAndModelSpend reads only \"model sonnet:\" and needs no change. Update the design decision in _lym/landing/summary.md that says the warning asks for a check of the price table."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1220
    summary: The overview's description of the cost report lists its cells and splits but not the new warning, which the package docs and the verb's help do describe.
    fix: "After the line \"It also splits the same runs' spend by session role, by model and by role and model together.\" in the report entry of docs/overview.md, add one line saying that each model with sessions of unknown cost gives a warning."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The change description names only the launch estimate as affected by the gap before a resume, but the cost report's hours for a run the timing report does not time are the union of session spans, so they now include that gap too.
    fix: "Extend the design decision that opens \"A resumed session's span includes the gap between its interruption and its resume.\" with one sentence: the cost report's hours for a run without a measured active time are taken from the session spans, so they include that gap as well. Change no code, since the longer span is what was asked for."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius reads costs, but the diff also changes the run record every session launch writes and the expected time that decides whether a launch waits for account room."
    fix: "In the Merge danger section of _lym/landing/summary.md set the line to \"**Blast radius:** shuttle\", the one module whose sessions carry the prices, the recorded spans and the launch estimates."
---

The prices, the warning in `lym report cost` and the resume path through a kept run directory are correct.
The tier0 tests of the five changed Go packages pass on this tree: `lym gate test` reported 3409 passed, 0 failed and 36 skipped.
The verdict is BLOCKING because the webster change does not reach most of the sessions it was made for.

### [BLOCKING] Webster's finished helper sessions are still never recorded

**Location:** `internal/shuttleengine/stop.go#StopStrand`, called from `internal/websterengine/recoverbatch.go:995` and `internal/gatefixer/await.go:135`

**Issue:** `recover-batch`, `fix-verify` and `fix-plan` start a session through `Starter.Start`, poll for its report or reply file and then call `StopStrand`.
None of them calls `Wait`, so `finalize` never runs for these sessions.
The polled file is the spec's only output file, so it exists when the work succeeded.
`recordStop` then finds that `stopOutcome` does not answer `stopped`, leaves the record as it is and reports nothing.
`finalize` and `reportStoppedSession` are the only two callers of `reportSessionEnd`.
The run directory is removed right after, so nothing can report the session later.

Only failed helper sessions are recorded, as `stopped`, and a stopped session adds no span.
In a loom run, Master runs on the loom's own runner, which was already tracked, so these helpers are what the webster CLI's runner starts.
The board entry's fault, that webster's sessions are missing from what the estimates are made of, therefore remains for them, and their launch estimate stays unknown.
The new text in `internal/webstercli/doc.go` and the change description both say each ended session is recorded, which is false until this is fixed.
`checkEndedSessionIsRecorded` does not catch it, because its seeded run has no output files.

The gate fixers that other runners start end through the same `gatefixer.Await`, so the fix covers them too.

### [MEDIUM] A resume without its earlier run directory loses the first start

**Location:** `internal/shedadapters/sessionusage.go#UsageRecorder`; the start is lost at `internal/shuttleengine/crashresume.go:135`

**Issue:** The sampler (`internal/loomshed/samplersession.go:265`) and PR-Review (`internal/landingshed/prsession.go:77`) set `ResumeRunDir` only when the directory still exists.
Their comments say it may belong to another machine or be swept.
The orphan sweep does remove the directory of a session stopped on purpose once its strand is gone.
`resumedSessionStart` then returns an empty time, and the new run's `createdAt` counts as the session's start.
When the session ends, `WriteSessionUsage` replaces its record, which held the right first start.
The goal asks for the first start to be kept when a session is resumed.

### [LOW] The unpriced warning gives the wrong advice for an engine without prices

**Location:** `internal/reportengine/costsplit.go:104`

**Issue:** `internal/shuttleengine/codexengine/doc.go:42` states that Codex implements no `MessagePricer`, so its cost stays unknown.
A window with landed Codex sessions therefore always shows a warning to check the price table, where no row can help.
The hub view already separates the two causes, in `internal/viewcli/costs.go`.

### [LOW] The overview omits the new warning

**Location:** `docs/overview.md:1220`

**Issue:** The overview describes the cost report's cells, fits and splits in detail.
The diff updated the matching package docs and help text but not this one.

### [LOW] The change description leaves out the effect on reported hours

**Location:** `_lym/landing/summary.md`

**Issue:** `priceRun` in `internal/reportengine/cost.go` falls back to `sessionSpans` when the timing report has no active time for a run.
A session resumed after a long pause now adds that pause to the run's hours.
The description mentions the gap only for the estimate's median.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes `launch`, `finalize`, the stop path and the relaunch path of `internal/shuttleengine`, and gives webster's launches an expected time that can hold them until an account has room.
A mistake there breaks more than cost figures.

## Focus verdicts

- **Warning, coverage:** `lym report cost` warns in both forms.
  The hub view already lists sessions of unknown cost by engine and model with a reason, so it needs no change.
  The raddle report is covered under Rejected.
- **Warning, population:** not a defect.
  `lym report cost` prints no by-day figures and no unlanded run, so the landed split covers every dollar figure it shows.
  The hub view's own list covers unlanded and live runs.
- **Resumed start:** kept through a crash resume, a second resume, both branches of an account relaunch, a re-prompt relaunch and an orch resume whose directory exists.
  It is lost with no `ResumeRunDir`, which is F2.
- **Longer span:** the report day uses the session's end first, and round timing uses `Result.StartedAt`, which is unchanged.
  The estimate is a median over spans that ended done.
  The hours fallback is F5.
- **Webster tracking:** its launch specs carry the role and `MasterRow` as the row name, and the recipe and profile come from the run record, so the keys are right.
  F1 is why finished helpers still add nothing.
  The wiring test checks only the recording half; the estimate is set by the same `TrackSessionUsage` call and `TestLaunchEstimator` covers it, so no further test is asked for.
- **Price table:** the three rows match both the record's table and Anthropic's price page, which I read this round, five-minute cache writes included.
  The search for the 5.5 and 5.6 model ids outside the research docs found no second price table.

## Rejected

- `lym report raddle` has no warning naming an unpriced model (lens:code-scope): its row already marks the actual cost as partial, and `lym report cost` names the model for the same landed runs.
- The `two-way` door call: `sessionStartedAt` is an optional key of the machine-local `run.json`, and a reader without it falls back to `createdAt`, so a revert undoes the change.
- The two comment lines of `launch` joined into one: the file is at its length limit, so the added field forced it.
