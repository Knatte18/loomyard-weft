---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/driftengine/verify.go#runAgent
    summary: A judge that ends without returning Done records no end of its window, so a resume's re-check still dates files written while the run sat halted as inside the judge session's window.
    fix: "In `runAgent` (internal/driftengine/verify.go), on the branch where `agent.Call` returns a non-Done outcome without error, probe the judge's chair with `p.tableFor()` and `p.deps.Seats.Probe`. When `live.Chair` is nil, record the end of the session on the mark through `WriteRecords`: add a `SessionMark` field `EndedAt string` with JSON key `ended_at,omitempty` in internal/driftengine/records.go, set to `stamp(p.now())`. In `changeTime`, when `mark.GuardHalt` carries no `At` and `mark.EndedAt` parses, end the window at `EndedAt` and word a file modified more than a second after it as modified after the judge session ended, so by another process, mirroring the existing after-halt branch. A clean re-check in `recordGuardHalt` clears `EndedAt` along with setting `CheckedAt`, since the resumed run reopens the session. Add one row to `TestDriftVerify` beside `AResumeOverASessionThatNeverReturnedNamesWhatWasRestored`: a judge that ends non-Done with no live chair, a file dated after that end, and the resume's halt naming it as another process's. Unverified: that every non-Done outcome of `agent.Call` leaves the chair in a state `Probe` reads correctly; I did not read shedadapters' multi-LLM producer."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/verify.go#changedSince
    summary: The clean re-check stamps CheckedAt with a clock read after the scan, so a live chair's write during the scan is later worded as made before the check that found the session unchanged.
    fix: "In `changedSince` (internal/driftengine/verify.go), move `now := p.now()` above `changes, err := snapshot.Changes(d)`, so the time `recordGuardHalt` stores as `CheckedAt`, and as a returned halt's `At`, is the scan's start. `changeTime` and `recordGuardHalt` keep taking that `now` unchanged. The fixture's clock is fixed per call, so the existing rows keep their expected stamps."
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/driftengine/verify.go#resumeJudgeSession
    summary: A resume that retakes a lost snapshot keeps the old window start and any earlier guard halt, so the resumed judge run's changes are dated from the first opening or worded as another process's after the old halt.
    fix: "In `resumeJudgeSession` (internal/driftengine/verify.go), in the `WriteRecords` closure that clears `scope.SnapshotLost`, also set `scope.JudgeSession.CheckedAt = stamp(p.now())` and `scope.JudgeSession.GuardHalt = nil`, since the snapshot taken right after holds every write before that time and the earlier halt's changes no longer apply to it. Update the `resumeJudgeSession` doc comment to say the retake starts a new window. In the existing `TestDriftVerify` row `a snapshot gone while the judge ran stops, and the next entry takes a new one` (internal/driftengine/verify_test.go:1678), assert after the second pass that `f.marksAtArrival[1].CheckedAt` equals `stamp(f.deps.Now())` and `f.marksAtArrival[1].GuardHalt` is nil, since the mark is closed by the time the pass returns Done; `marksAtArrival` records the mark at each judge arrival (verify_test.go:294)."
---

The diff makes the second change the board entry asks for, in part, and relies on `bad309726` (#373) for the first.
That commit is an ancestor of the merge base.
At HEAD, `judgeAskCopies` (`internal/driftengine/judgesnapshot.go:448`) exempts the kept `asks.json` and the report copies of the judge spawn's own asks.
It builds the paths through `worktreeRel` from `ParentReviewFilesOf(location.AnchorPath())` (`internal/loomcli/driftwiring.go:177`).
So a checkout whose `_lym` sits under a subdirectory, as in the incident's `src/csharp/NORCE.Models/_lym/kept/asks/...`, gets the same exemption.
Every added or changed ask must be the spawn's own, which ties the write to the judge's process: that is the entry's second option.

The window change is correct on the incident's sequence.
A returned halt, a clean re-check that clears it, and a later halt of the resumed run now start the window at the re-check.
Files dated while the run sat halted are worded as modified before that check.
The `Root-Cause:` trailer names the defect the diff removes.
The test row `AResumedRunsWindowStartsAtTheCheckThatFoundNothing` fails if `CheckedAt` is not persisted or not used as the window start.
`doc.go`, the field comment and the function comments agree with the code.

### [MEDIUM] A judge that ends without returning Done leaves the window open across the halt

**Location:** `internal/driftengine/verify.go#runAgent`

**Issue:** The entry asks that the judge window close when the judge session ends.
The diff restarts the window at a clean re-check, but nothing records an end for a judge whose `agent.Call` returns a non-Done outcome (`verify.go:1118-1120`).
No halt time is recorded on that path.
The resume's re-check runs `changedSince(..., false)`; when it finds a change, `recordGuardHalt` keeps `At` empty.
`changeTime` then ends the window at now and starts it at `OpenedAt` (`verify.go:746-764`).
A file written by another process while the run sat halted reads as "inside the judge session's window ..., so by the judge session or a process working beside it".
The incident describes exactly this misattribution.
A still-live chair has not ended, so an end is recorded only when the probe finds no chair.

### [LOW] The clean re-check's CheckedAt is read after the scan

**Location:** `internal/driftengine/verify.go#changedSince`

**Issue:** `changedSince` calls `snapshot.Changes(d)` at `verify.go:693` and reads `now` at `verify.go:697`; `recordGuardHalt` stores `stamp(now)` as `CheckedAt` (`verify.go:779`).
A still-live judge chair that writes a file after the scan hashed it, but before `now`, passes the check.
Its write then predates `CheckedAt`, and the next halt words it as modified before the guard check found the session unchanged.
The gap is as long as hashing both checkouts and the scratch directory takes.

### [LOW] A snapshot retake on resume keeps the old window and halt

**Location:** `internal/driftengine/verify.go#resumeJudgeSession`

**Issue:** When the snapshot is lost, `settleOpenSession` (`verify.go:648`) or `judgeSessionChanged` (`verify.go:666`) records it lost.
Neither calls `recordGuardHalt`, so `CheckedAt` does not advance.
`resumeJudgeSession` (`verify.go:603-614`) clears the flag and retakes the snapshot without touching the mark.
A change the resumed run makes is then dated against a window from `OpenedAt`, or from an older `CheckedAt`, which spans the halted time the entry wants left out.
When a returned halt's `GuardHalt.At` survives, the resumed judge's own write is worse off.
`changeTime` (`verify.go:750-751`) words it as made after the guard halted the returned judge session, so by another process.
`changedSince` also leads with the resume wording and lists the old halt's changes as restored.

## Rejected

- Door `two-way` against the new `checked_at` key in scope.json: the key is optional and additive, and under PATTERN-tolerant-records an older binary neither refuses it (`decodeRecord` uses plain `json.Unmarshal`, `recordsguard.go:71`) nor drops it on a rewrite (`internal/state` merges structs key by key). A revert therefore breaks no reader, and the call holds; blast radius `drift` covers the package and the scope record it writes.
- An extra records commit per clean re-check breaking the guard's own snapshot: the commit moves the records HEAD, but `lymWrittenRecords` exempts scope.json and judged.json while they match their newest Drift-Records commit (`judgesnapshot.go:545-566`), and the baseline digest is untouched.
- A stale `CheckedAt` carried into a new session: `openJudgeSession` (`verify.go:590`) writes a fresh mark and `closeJudgeSession` (`verify.go:438`) zeroes it, so no session inherits another's value.
