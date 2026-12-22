```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff to the board entry's goal points.

**Decisions, and the changes that build each** (decision record alone; it holds no `Added after Discussion` entry)
- **G1**, price rows for Opus 5.6 and Sonnet 5.6: C1.
- **G2**, Sonnet 5.5 cache read at 0.10: C1.
- **G3**, a visible warning for a model without a price "where costs are reported": C2, for `lym report cost` only (finding 2).
- **G4**, webster's runner gets the launch estimate and span recording: C3.
- **G5**, keep a session's first `CreatedAt` when it is resumed: C4, for resumes whose earlier run directory still exists (finding 1).

**Changes, and the decision each traces to**
- **C1**, `pricing.go` rows and source comment, plus the `pricing_test.go` rows: G1 and G2. All stated figures match the record's table. The 5-minute write prices, which the table lacks, follow the file's 1.25x rule.
- **C2**, `CostReport.Warnings`, `unpricedModelWarnings`, the JSON key and the markdown lines: G3. The help text, both `doc.go` edits and the `cost_test.go` assertion are forced by it.
- **C3**, the `TrackSessionUsage` call in `wireHub`: G4. The `doc.go` paragraph and `checkEndedSessionIsRecorded` are forced by it. Leaving standalone mode untracked is consistent with G4, since it has no hub history.
- **C4**, `SessionStartedAt`, `resumedSessionStart`, `sessionStart()` and their use in `finalize` and `reportStoppedSession`: G5.
  - Clearing the field on a fresh relaunch (`accountrelaunch.go:321`) is forced by it, and so are the doc and test edits, `claude-accounts.md:222` included.
  - A new field in place of an old `CreatedAt` still meets G5's purpose. The change description gives the reason: the newest run of a role is picked by `createdAt`.
- **C5**, two comment lines of `launch` joined into one (`run.go:719`): no goal asks for it, but C4 forces it. `run.go` sits at its ratchet of 1852 lines (`cmd/lym/filelength_test.go:50`), so C4's added line needed one removed.

No change is unrequested scope.

**Findings**

1. **LOW, scope, `internal/shuttleengine/crashresume.go:134`**
   - **Summary:** a resume with no `ResumeRunDir`, or whose run directory is gone, does not keep the session's first start, so G5 is only partly built.
   - **Who hits it:** the sampler and PR-Review callers set `ResumeRunDir` only when the directory exists (`internal/loomshed/samplersession.go:265-269`, `internal/landingshed/prsession.go:77-81`). Their comments name both causes: another machine, or a sweep.
   - **Why it is reachable:** the orphan sweep removes the directory of a deliberately stopped run once it is past the age guard and its strand is gone (`internal/shuttleengine/rundir.go:490-503`).
   - **Effect:** `resumedSessionStart` then returns "". At the session's end, `WriteSessionUsage` replaces that session's record with one that starts at the resume (`internal/shedrun/usage.go:138-145`). The first start was in the replaced record's `started`. The launch estimate is affected only if such a session ends `done`.

2. **LOW, scope, `internal/reportengine/raddle.go:269`**
   - **Summary:** `lym report raddle` also reports costs (`ActualUSD`), but a session of unknown cost only sets `ActualPartial`. No warning names the model, so G3 is not built there.
   - **Evidence:** `raddle.go:267-280`; the diff adds the warning only at `internal/reportengine/cost.go:222`.
   - **Surfaces I checked that need no change:** the hub view already lists unknown-cost sessions by engine and model with the reason "not in the price table" (`internal/viewcli/costs.go:142-151`, `internal/hubview/cost.go:403-404`). `lym report cost` prints dollars only for landed runs, so warnings from `ByModel` cover every dollar figure it prints.

**Tool calls**
- One Bash call read the file-length ratchet entry and line counts for `run.go`, and the body of `sweepOrphans` with its caller. My context lacked the ratchet, and my inherited search for the sweep had failed on a wrong file name.

I created no throwaway repository.
