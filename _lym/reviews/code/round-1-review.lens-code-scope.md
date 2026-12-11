```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the amended board entry, and each goal point to the changes that build it.

**Per change → decision**

1. `gitrepo.Repo.FirstParentChain`, its pin in `cmd/lym/gitrepoboundary_test.go`, the `gitrepo/doc.go` line and the tier1 rows in `firstparentreads_integration_test.go` → Exports: "a gitrepo first-parent read that returns each commit's committer date and message". The method also returns tree, author and author date. The twin test needs those ("a commit with its tree, message, author and dates"), so the extra fields are forced by the traced change. The boundary pin and doc line are forced by the new git-running method.
2. `fabriccore/boltsquashday.go` (`EffectiveDays`, `SquashTrailer`, `ChainFoldsDay`, the trailer constants) and its three tier0 tests → Delivers: "D2's effective-day step … and the read of the `Lym-Bolt-Squash: <yyyy-mm-dd>` and `Lym-Bolt-Squash: baseline` trailers, as pure fabriccore functions with their own tier0 rows". `ChainFoldsDay` is the folded-day fact the goal names.
3. `fabriccore/boltrealign.go` (`RealignFacts`, `GatherRealignFacts`, `RealignVerdict`, `RealignBase`) and `TestRealignVerdict` → Delivers: "one fabriccore verdict for an origin tip that does not descend from the last-held tip" and "the newest value the local head descends from as the last-held tip … that tip's effective day … twin … folded". Exports: "the fabriccore realign verdict and its snapshot fields".
4. `fabricengine/boltrealign.go` `readBoltRealign` / `judgeBoltRealign` → Delivers: "the engine reads every value of the tracking ref's reflog through `gitrepo.Repo.Reflog` (not through `fabriccore.TrackingValues`)".
5. `fabricengine/boltrealign.go` `realignBolt`, `replayOrRealignBolt`, `realignOrReplayBoltOntoUpstream`, plus the `fabricengine/doc.go` lock bullet → Delivers: "moves or replays under the board write lock and the push lock, judging again under them". Takes: "the retry's new consult and the mover live in a new file of `internal/fabricengine`".
6. Bolt pull consult (the `boltpull.go` `FieldBoltRealign` and `Base` on the action, the `bolt.go` field registration, the `Base` branch in `runners.go` `replayBoardCheckout`, the `boltpull_test.go` rows, the `fabriccore/doc.go` line) → Delivers: "consulted by the three judges" (the Bolt pull rule).
7. `JudgeBranch` case plus `BranchFacts.Realign`, the realign read in `originreconcile.go` `judgeBranch`, the `originjudge_test.go` row → "consulted by the three judges" (`JudgeBranch` in the origin reconcile).
8. `pushclassified.go` `retryBoltPush` calling `realignOrReplayBoltOntoUpstream` (line count unchanged at the 1098 cap) → "consulted by the three judges" (the rejected-push retry).
9. `ReplayFacts.Base`, the `base` parameter of `runReplay`, the base branch of `readAhead`, the relaxed `ReplayRule` empty-ahead check and the `ActionRecordsReplay` doc → forced by 5 and 6. A realign is a replay from the last-held tip. D6 is the elaboration the goal's "moves or replays" relies on: "The replay takes the last-held tip as its explicit base".
10. `BoltLocalCommits`, used in `divergedDetail` and `readEndedCandidates`; the `readOriginEnded` `judged` parameter; the `CommitsNotIn(head, base)` change in `reconcileRecordsBranch` → forced by 6, 7 and 9. Without them the ended set and the stop wording would count the whole old history as local commits after a realign.
11. Commit `9b195aca` (the absent-Bolt row expects `[L]`) → forced by 3, a test correction.

**Per goal point → changes**

- One fabriccore verdict for an origin tip not descending from the last-held tip: change 3.
- The three judges consult it: Bolt pull rule, change 6; `JudgeBranch`, change 7; `retryBoltPush`, change 8.
- The engine reads every reflog value through `gitrepo.Repo.Reflog` and takes the newest value the head descends from: changes 4 and 3.
- Snapshot fields: the tip's effective day, twin, and folded-day facts: change 3, using change 2 and change 1.
- Move or replay under the board write lock and the push lock, judging again under them: changes 5, 6 (pull judged under lock), 7/5 (reconcile re-judges in `replayOrRealignBolt`), 8/5 (retry judges under its held locks).
- Every other case keeps the `BoltSkipDiverged` path: changes 3 (`RealignKeep`, empty `RealignBase`) and 6 (an empty `Base` replays as before).
- D2 effective-day step and trailer read as pure fabriccore functions with tier0 rows: change 2.
- The gitrepo first-parent read: change 1.
- The realign mover in a new `internal/fabricengine` file, with `pushclassified.go` held at its cap: changes 5 and 8.
- The reflog expiry after a realign is left to bolt-squash-daily: no change builds it, correctly, since the entry excludes it.
- Added after Discussion (parent, 2026-12-11), the operator's confirmation of D1, D3, D7 and D4 and the daily squash at the dobby's first action of a day: it asks nothing of this part. No change builds it, and none should.

**Findings**

None. Every change traces to a goal point or is forced by a traced change. Every goal point this part delivers is built by at least one change.

Outside my lens, one sentence: picking the last-held tip happens in the fabriccore function `GatherRealignFacts`, through injected git reads, not in the engine as the goal's wording puts it. That placement belongs to the PATTERN-fabric-core check, not to scope.

Tool calls: none. Throwaway repositories created: none.
