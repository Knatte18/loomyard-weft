```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal and branch the cards add, I checked whether a real entry point can reach it and whether the guarded site recurs unguarded.

**Findings**

1. **BLOCKING** (Card 6, the seam refusal). Card 6 re-signs `withoutFinalizeEntered` to return an error and says `replayWeft` and `replayBolt` are "its only callers". That is false. `internal/fabricengine/originreconcilemoves.go:607` returns `withoutFinalizeEntered(l, ended), nil`. Card 6 does not list that caller (the function holding it, around lines 540–607), so the card breaks the build. The refusal on the origin reconcile's ended-set path is also left unplanned: no card says whether the error is returned there or how it is classed.

2. **MEDIUM** (Card 6, Paths). The guarded site recurs unguarded. Card 6 says "`weftRunSlug`'s one caller, `Fabric.weftEndedByOrigin`" and guards only that caller with `refuseUnsuppliedSeams(fabriccore.SeamRunRecordPaths)`. A second caller exists at `internal/fabricengine/originreconcilemoves.go:585`, in the origin reconcile's ended-set read, and it calls `weftRunSlug` per path of every local commit ahead.
   - After card 6, `weftRunSlug` reads `RunRecordPaths.RunsRootRel()`. In a process with that seam unset, this site dereferences an absent seam instead of refusing.
   - `ReconcileOrigin` may refuse earlier through `fabriccore.OriginJudge`'s `RefuseUnsupplied` (`internal/fabriccore/originjudge.go:86`), but the card neither claims nor checks that `SeamRunRecordPaths` is in that `needed` list.

3. **MEDIUM** (Card 6, the seam refusal). The two new engine refusal branches have no test that reaches them:
   - `withoutFinalizeEntered`'s `refuseUnsuppliedSeams(SeamRunRecordPaths, SeamStatusCodec)`;
   - `weftEndedByOrigin`'s `refuseUnsuppliedSeams(SeamRunRecordPaths)`.

   The card names `TestRefuseUnsupplied`, which calls only the core rule, and `TestReconcileOrigin_RefusesAnUnsuppliedSeam`, which drives a different verb. Neither reaches these sites; the rubric's "Reachability of a prescribed refusal" does not accept a test that calls only the refusal's constructor. The weft branch of `withoutFinalizeEntered` is also unreachable for a missing `SeamRunRecordPaths`: on the pull path, `weftEndedByOrigin` refuses first (card 6). Only a missing status codec, or the Bolt, push-retry (`pushclassified.go:1092`, `:1189`) and origin-reconcile paths, reach it.

4. **MEDIUM** (Card 5, the upstream run). The new `refuseUnsuppliedSeams(SeamRunRecordPaths, SeamStatusCodec)` in `UpstreamRunUnfinished` names no reaching input or test. `TestUpstreamRunUnfinished` runs on a `newTakeoverHub` hub, whose seams are installed, so it never reaches the refusal.

5. **MEDIUM** (Card 5, the rule, step 4 and the seam-call runner). One branch changes its wording. Today a status at the previous transition that does not parse fails in `statusAtCommit` with `parse the status of %q at %s: %w`. Card 5 deletes `statusAtCommit`, and parsing now happens inside `StatusCodec.Rewind` (card 4: "A parse error is returned unwrapped"). The seam-call runner wraps that error as `write the status of %q as the previous transition left it: %w`. So this reachable branch (a malformed status record committed at a transition) no longer gives today's text, which contradicts card 5's "keeps every error text" and D5. No row covers the branch.

6. **MEDIUM** (Card 9, the hub pull). `HubPairSideOutcome` is "the decision once its reads are made", yet it answers the skipped-git and beam-with-no-upstream cases. In `pullPairSide` (`internal/fabricengine/hubpull.go`), those two return before `Open` and before `lockPair` takes the parent lock. If the judge is asked only after the pull's reads, those two rows guard states the engine has already passed, and the lock and pull run first: more git processes (D2) and a lock taken where today's code takes none (D4). The card does not say that the pre-lock answers are asked before the lock.

7. **LOW** (Card 9, the hub pull). The card says `pullBoardSide` asks `HubPairSideOutcome` for its moved-or-current answer. That judge's facts include `WeftPulled`, and a false value stops the side. The board side has no weft arm, and the card does not say what a board side sets there, so a zero-valued `WeftPulled` would read the board side as stopped.

8. **MEDIUM** (Card 12, the deleted tests). Deleting `TestReconcile_RefusedStaleRemovalReportsNothing` leaves `applyStaleRemoval`'s engine branch untested: a `removeWarpJunction` refusal from `destroy.go` is logged, the exclude-strip is skipped and the junction is not counted as removed. `AfterStaleRemoval` holds only the verdict once the removals ran. That the refused junction's exclude entry stays, and that nothing is counted, are effects no core row can see, and no kept test reaches a refused removal.

9. **LOW** (Card 6, the Finalize check). The refusal in `withoutFinalizeEntered` fires whenever `ended` is non-empty. A set holding only `EndedHandedOver` entries never calls `finalizeEntered` today and reads no seam, yet it would now be refused in an unsupplied process. The guard is broader than the state it protects.

10. **LOW** (Card 8, the weft arm). `JudgeUnmovedWeft`'s no-upstream row covers a state that cannot occur. `settleUnmovedWeft` runs only after `pullWeftArm` has found `weftHasUpstream` true (`internal/fabricengine/pull.go`, `pullWeftArm`). The `!hasUpstream` branch can be reached only if the upstream config vanishes between two reads, and no named input reaches it.

**Tool calls**

- I grepped the callers of `finalizeEntered`, `withoutFinalizeEntered`, `readEndedSet`, `weftRunSlug`, `replayWeft`, `replayBolt` and `runDirectorySlug`, plus `pull_integration_test.go`'s `boardkit` uses. My context had no caller list for these unexported members.
- I read `internal/fabricengine/originreconcilemoves.go:560-610` and grepped the existing `refuseUnsuppliedSeams` and `RefuseUnsupplied` sites. I needed them to check whether the second `weftRunSlug` site and the uncovered `withoutFinalizeEntered` caller are guarded.
