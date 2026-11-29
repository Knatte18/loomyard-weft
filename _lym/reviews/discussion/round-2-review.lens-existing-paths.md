```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced where the record's new and changed state meets code that already runs.

**Paths traced, per decision**

- **D3 and D5, the merge record's aligned and merged tip:**
  - Parent-Align's `readAttempts` and `align` read `earlier.AlignedTip` (`internal/landingshed/parentalign.go:327,351`). Survives on this machine.
  - Finalize's merge record write keeps `before.earlier.AlignedTip` (`internal/landingshed/finalize.go:1585`). Survives.
  - `taskMergeBase` (`internal/loomcli/subjects.go:129-143`) computes `MergeBase(record.MergedTip)`. It feeds ReviewBase and VerifyMergeBase (`internal/loomcli/wiring.go:817-819,960-961`). With D5's merged tip recorded, the review range starts at the merged tip, so A's change stays out of B's range. Survives.
  - The record's file is under `.lym/loom`, which is never tracked (`LoomScratchDir`, `internal/loomengine/config.go:258-264`; `internal/loomcli/landingdeps.go:344`). D5's "each step that writes a mark commits it" cannot hold for this record. It breaks on a re-created pair (see F1 below).
- **D5 step 1 and step 8, the plan amendment record:**
  - Plan-Bouncer's `CommitPlan` removes the record once the live settle judged it (`removeSettledAmendment`, `internal/loomcli/wiring.go:184-200,1162-1170`).
  - So Bouncer's Done enters Dependency-Await with the record gone, and step 1 is Done. Survives.
  - Webster's existing `on_reroute` ring comes back through Plan-Bouncer into Dependency-Await with a settled record and no amendment record, so it is Done too. Survives.
- **D5 step 4 and D3, the drift branch point:**
  - The `BranchPoint` seam (`internal/loomcli/driftwiring.go:137,186`) is read by three paths:
    - Drift-Baseline's `checkCapture` (`internal/driftengine/baseline.go:211`);
    - Drift-Await's ways forward (`internal/driftengine/await.go:77,119`);
    - the capture child's `checkMain` (`driftwiring.go:139-160`).
  - Changing the seam covers all three. Survives.
  - Drift-Await's `capture.Head != head` check (`await.go:92`) passes after a re-capture at the merged tip. Survives.
- **D6, the act rule and its asides:**
  - `hubRunVerdict` gives every loom verb the same `Aside{ShedPause: true}` (`internal/loomcli/ownercheck.go:166`). D6 needs `goto` to set Park aside and `resume` not to, so the plan has to give goto and resume different asides. The record names which verbs set Park aside, so this survives as written.
  - `slotsTaken` reads `NoSlot` (`internal/dobbyengine/starts.go:323-331`). Survives.
  - The dobby's `Judge` reads (`internal/battencli/dobbyreads.go:256`, `internal/battencli/overview.go:245`) pass `Aside{}`, so they read Parked. Survives.
  - The dobby has no resume pass today: a halted or paused run gets no pass until a hand pass (`internal/dobbyengine/doc.go:55`). D6 describes its resume pass as new. Consistent.
- **D9, `ahead_of`:**
  - It joins `replayFields` (`internal/boardengine/replay.go:193-218`). Survives.
  - Board status text comes from `TransitionState` (`internal/runfsm/state.go:137`), which D9 leaves unchanged. Survives.
  - The run lock (`internal/boardengine/runlock.go:79-90`) refuses writes that change a run-held entry's scope. Unverified: I could not read which fields it counts as scope, so I could not check whether a write to `ahead_of` on B's own entry passes it.

**Findings**

- **F1 — LOW, design.** Location: `_lym/discussion/decision-record.md:165` (D5 step 7), also D3 at `:102`.
  - Summary: D3 and D5 step 7 set the merge record's aligned tip, and D5 says each mark is committed with its step. But the merge record lives in `.lym/loom` and is never tracked, so that write is never committed.
  - A pair re-created from origin, for example after a takeover, holds no merge record, so it has no aligned tip and no merged tip. Parent-Align then falls back to the fork point (`parentalign.go:327-328`) and `taskMergeBase` falls back too (`subjects.go:136`). The record never mentions this.
  - Evidence: `internal/loomengine/config.go:258-264`, `internal/loomcli/landingdeps.go:344`, `internal/loomcli/subjects.go:129-143`.
  - Suggested fix: say plainly that the aligned tip lives only in the local, untracked merge record, and that a re-created pair reads the merged tip from the plan-ahead record, which is tracked.

**Tool calls**

1. Grepped for the amendment record's removal, the drift diff base and the dobby resume. My context had none of them.
2. Read `removeSettledAmendment`, the Plan-Bouncer commit seam, the ReviewBase wiring and the dobby doc's resume text, to see who clears the amendment record and what base drift reads.
3. Grepped for `verifyMergeBase` and the merge record's readers, to see how ReviewBase uses the merged tip.
4. Located `verifyMergeBase` and the merge record fields that `subjects.go`, `landingdeps.go` and `finalize.go` read, to check that those readers survive D5's write.
5. Read `LoomScratchDir`, to learn where the merge record lives and whether it is tracked.
6. Grepped for the run's board lock, to check D9's write to B's own entry. The scope field list was still out of view.
