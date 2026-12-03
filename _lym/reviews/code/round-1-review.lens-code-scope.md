```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I mapped each change in the diff to the entry's goal points and the one added decision, then listed the scope gaps.

**Decisions** (the goal points under the record's `## Goal`, plus its one `Added after Discussion` entry):
- G1: Removing a pair removes every branch the pair made, including the slug's own code and records branches, whatever is checked out. It never deletes a colleague's branch.
- G2: Find which landing or reconcile step resets the parent while another run's landing sits on it unpushed, and make that step keep commits it did not make.
- G3: Measure one run listing before and after (CPU-seconds and git process count). If git handle setup still shows, open one handle per listing in `NewRunListing` and pass it to the six named fabric reads.
- A1 (added): Run listing measured before and after: three before and three after calls of `lym beam status -vv` under `/usr/bin/time -v`, with the machine load reported per call.

**Per change:**
- C1, the removal's own-branch facts, actions, follow-up job and result fields (`fabriccore/removal.go`, `teardownjob.go` `Then`, `action.go` `RemoteThen`, `fabricengine/remove.go` `inspectPair` and `readOwnRecordsTip`, `remoteteardown.go`, `runners.go`, `fabriclayout/verbresults.go`): traces to G1.
- C2, the `removal_test.go` rows and the `broadflows_test.go` subtest: forced by C1.
- C3, the hand-over guard on other runs' landings (`fabriccore/handover.go` `OtherLandings`, `landingreads.go` `OtherRunLandings`, `fabricengine/handover.go` `readParentAhead`): traces to G2.
- C4, the `handover_test.go` row and `TestOtherRunLandings`: forced by C3.
- C5, `RepoHandles` and `sharedSnapshotReader` in `snapshotread.go`, the handle parameter on the six fabric reads in `snapshotorigin.go` and `replay.go`, and `NewRunListing`/`hubRunReader`/`originParkMark` in `pairteardown`: traces to G3.
- C6, the call-site updates in `battencli`, `loomcli`, `runpusher`, the `fabriccli` test and `pairteardown/doc.go`: forced by C5's signature change.
- C7, the measurement table in `_lym/landing/summary.md`: traces to A1 and G3's measurement half. It is not in the diff.

**Per decision:**
- G1: C1 and C2.
- G2: C3 and C4 cover the hand-over path only. The run pusher's reset path is left as is (see finding 1).
- G3: C5 and C6 build the handle half. The measurement half is partly unmet (see finding 2), and the handle was built without the measurement showing handle setup (see finding 3).
- A1: C7, with machine load per call reported.

**Findings**

1. **MEDIUM, scope.** `internal/runpusher/parent.go:393` (`payOwedSteps`), which the diff leaves untouched. G2 asks to make the resetting step keep commits it did not make. The change description (summary.md lines 29–31) names a second reset path, the run pusher's `ResetToOrigin`, and says a landing made between its `AheadByOnly` check and the reset "would still be lost", then leaves it as it was. The incident's resetting process is unestablished (summary.md line 28), so this path is an equal candidate for G2. No change builds G2 for it, and no added decision excuses leaving it.
   - Evidence: `internal/runpusher/parent.go:384-393` checks `AheadByOnly` and then calls `ResetToOrigin`. `settleLandings` (line 434) and its callers (lines 644, 654, 689) take no parentlock in that file. `ResetParentToOrigin` resets to the upstream SHA: `internal/fabricengine/destroy.go:2361-2383`.

2. **MEDIUM, scope.** G3's measurement half, in `_lym/landing/summary.md` lines 41–55. The entry asks for "CPU-seconds and git process count" before and after. The report gives CPU and wall time only: no git process count appears in either set.
   - Evidence: summary.md lines 45–55.
   - The handler should also judge this related claim, which goes beyond scope. Summary line 55 says `/usr/bin/time` "counts this process alone and not the git processes it starts". But `time -v` reports the rusage of waited-for children, and lym's starters wait on their git children (PATTERN-child-processes).

3. **LOW, scope.** C5. G3 makes the handle conditional: "If git handle setup still shows, open one repository handle per listing." The summary reports that the measurement "neither show[s] nor rule[s] out a saving" (line 54) and shows no handle-setup cost, yet the handle change was built anyway.
   - Evidence: the Goal text in `decision-record.md`, and summary.md lines 41 and 54.
   - It stays LOW because the change follows the entry's named design and every signature change is forced by it.

No unrequested scope: every hunk traces to G1, G2 or G3, or is forced by a traced change.

Tool calls:
- One grep for `parentlock` and the callers of `settleLandings` in `internal/runpusher`. My context had `payOwedSteps` and `settleLandings` but not whether their callers hold the parent lock.

No throwaway repositories created.
