```yaml
lens: code-affected-set
outcome: reported
```

I reviewed what the diff's changes force outside the lines it touches. One consumer is left wrong (F1), and two comments are left false or incomplete (F2, F3).

**Affected set, per change**

1. **Webster's keep-begun code moved to `runplan.KeepBegunBatches`**
   - Caller `rebaselineBatches` (`internal/websterengine/rebaseline.go:164`): covered. The refusal text comes out the same, and `ErrRebaselineCardSetChanged`, the fresh-restart steps and the `CheckBatchOrder` call are kept.
   - `TestRebaseline_CardSet` asserts both refusal shapes: covered, unchanged.
   - `cardNumberInt` and webster's imports still have users: covered.
   - Docs on `rebaselineBatches`, `Rebaseline`, websterengine's `doc.go` and runplan's `doc.go`: still true.
2. **`reentryWayForward` removed; mismatches now end in `begunBatchWayForward` or `partitionWayForward`**
   - No reference to the old constant remains in Go code. The test asserting its text is rewritten. No doc, stencil or spec quotes it: covered.
3. **Re-entry and in-flight resume record a new partition**
   - Readers `MapPartition` (resume, record and begin paths), `PendingPartition`, `PendingPartitionKeepingBegun` and `Progress`: covered. Each reads the partition after it is replaced, or accepts either form.
   - Loom's plan gate and `LastBegunCard`/`FrozenPlanFiles` read batch records, not the partition: covered.
   - Doc comment of `resumeAttempts`: not covered (F3).
4. **A verify stop can return to batching, so a batch can now follow a verify fixer**
   - `nextFixerRung` and `finishRun`'s re-entry fixer: they read the kept fixers and the cleared stop as the change description says.
   - `fixCommitLines`, through `writeSummary`: not covered (F1).
   - Weaver's `doc.go` on a verify that fails again: not covered (F2).
   - The `State.Stop` comment: covered.
5. **Edited done cards are checked at every re-entry**
   - `adoptPlan` keeps the check and its message. The plan gate refuses the same edit. Test row present: covered.
6. **Needs-parent re-entry refreshes card hashes**
   - `EditedDoneCards`, the reader of those hashes: covered.
7. **Rule documents, stencils and commit message**
   - The orch role's route (`decision add --amends-plan`, `goto`, `resume`) is now true for Weaver. No stencil, spec, `docs/overview.md` or `pattern/` text I searched describes the old refusal.
   - No PATTERN change is declared. The two `Loosened-Check:` lines name the two old rows, and `Root-Cause:` names the defect the diff removes: covered.

**Findings**

**F1. MEDIUM, design: `internal/weaverengine/verify.go`, `fixCommitLines`**
- **Summary:** the run summary drops the commits and `Pattern-Departure:` trailers of every verify fixer that ran before the added cards were built.
- **Evidence:** `fixCommitLines` lists only commits in `st.LastEnd..HEAD`. `endAttempt` moves `State.LastEnd` to HEAD whenever an attempt ends (`internal/weaverengine/record.go:121`). Before this diff no batch could follow a fixer, so that range always held every fixer commit.
- **Cause in the diff:** the branch at `internal/weaverengine/resume.go:417-420` now sends a verify stop back to batching.
- **Case:** two batches done, three fixers commit `fix:` changes, the verify stops, and card three is added and built. `LastEnd` is now card three's end. `## Verify gate fixes` still lists the three fixers, but none of their commits or departures. The new batch does not report them either, because its departures are read from its own start commit, which is after the fixes.
- **Fix:** read the fixers' commits from a point before the first fixer, leaving out the ranges of later batches. Extend `AddedCardAfterAVerifyStopIsBuilt` only if a test is wanted.

**F2. LOW, consistency: `internal/weaverengine/doc.go:96`**
- **Summary:** "Any other stopped batch, or a verify that fails again, gets one attempt or fixer on the last rung" is false for a verify stop re-entered with added cards.
- **Evidence:** that path clears `st.Stop` (`resume.go:418`), so `reentryFixer` is false at `run.go:842`. With the ladder spent, `run.go:846-854` stops the row with no fixer. The change description states this behaviour, but the package doc does not.
- **Fix:** limit the sentence to a verify re-entered with no card left to build, and say that earlier fixers still count after added cards.

**F3. NIT, consistency: `internal/weaverengine/resume.go:110`, `resumeAttempts`**
- **Summary:** the doc comment says only that it resumes in-flight attempts. It now also replaces the recorded partition and refuses a plan that changes a begun batch's card set.
- **Evidence:** the call at `resume.go:122`. `scribe:code-quality` requires a docstring to say what changes.
- **Fix:** add one sentence naming the partition change and the refusal.

**Tool calls (3)**
1. A search of code, docs, contracts, `pattern/` and plugins outside weaver and runplan for wording about the old refusal, re-entry and partition. My context held only narrower searches.
2. Read runplan's `doc.go`, the head of `rebaseline.go`, the uses of `cardNumberInt`, part of loomshed's `weaver.go`, and the identity helpers in runplan's `state.go`. The manifest lacked these.
3. A search for every reader and writer of Weaver's stop and fixer state. My context had no full list.

I created no throwaway repository.
