```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal, branch or test row that cards 1–11 add, I traced whether a real entry point reaches it.

**Per guard: reachable or not**
- Card 4, `CodeTipSettleRule`'s refusal of an unsupplied seam (run_record_paths, run_locks, status_codec): reachable. `battencli` give-up calls `ReturnToPreviousTransition`, which reaches it with the codec unset. Its test row cannot show that the refusal comes before the fetch (finding 2).
- Card 4, the "names no code tip" and "holds no status record" stops: reachable, the same as today's branches (`codetipsettle.go:92-103`).
- Card 4, `UpstreamRunUnfinished`'s seam refusal: reachable from `fabriccli/anchordeps.go:177` with the codec unset.
- Card 5, `Fabric.Pull`'s up-front refusal of the run-records paths: reachable. Every `weftRunSlug` and `runDirectorySlug` site sits behind a refusal of that seam:
  - `pull.go:537`, `:392` behind this new refusal;
  - `pushclassified.go:1082`, `:1092` behind `PushPairAnchored` and `coalescePushSides` (`pushanchored.go:254`, `coalesce.go:150`);
  - `originreconcilemoves.go:585`, `:259` behind `OriginJudge` (`originjudge.go:81`).
- Card 5, the new error branch of `withoutFinalizeEntered`:
  - reachable through `Bolt.Pull`: `pullFetched`, then `endedByOrigin`, then `replayBolt` (`bolt.go:367-371`, `replay.go:741`);
  - reachable through `Bolt.PushRecorded`'s retry into `replayBolt` (`pushclassified.go:1189`);
  - at `readOriginEnded` it is the fail-loud wiring guard the card names.
- Card 5, `pushClassified`'s pass-through of a retry's refusal: reachable. A refusal returned by the retry comes back through `job.run` (`pushclassified.go:156-162`). Only the board input is tested; the records input reaches the same code.
- Card 5, `TestReplayFinalizeCheck`'s row "a pair status that does not decode counts as entered": reachable through `finalizeEntered`'s read-error path (`replay.go:261-267`).
- Card 6, `ClaimedAsideSlug`'s empty-entry answer: reachable. `setAsideTag` turns `""` into `replayer/&lt;ledger&gt;` (`replay.go:551-557`).
- Card 2, `FileAtRevision`'s `nil, false, nil` branch and `StencilBaseByStamp`'s skip of a revision without the path: not reached by the test the card names (finding 1).
- Card 7, the steps of `JudgePullOpening`, `JudgeUnmovedWeft` and `WarpPullNext`: reachable, each mirroring a branch of today's code (`pull.go:239-249`, `:341-404`, `:591-656`, `:700-751`).
- Card 8, `BoltPullNext`'s answers: reachable. But the judge has no answer for a replay error that is neither dirty nor diverged (finding 3).
- Card 8, the skipped-git and beam-without-upstream answers of `HubPairSideBeforePull`: reachable.
- Card 9, the `FastForwardRule` refusals and the skipped weft pull: reachable (`parenttips.go:273-298`, `:336-339`).
- Card 11, the verdict functions: reachable over the reads the card says it keeps.
- Card 3, the claim that a partial install never meets a nil function: not held (finding 4).

**Findings**

1. MEDIUM, consistency. `_lym/plan/02-stencil-source.md`, Tests paragraph.
   - Summary: the card says `TestStencilBaseByStamp` reaches `FileAtRevision`'s not-found branch ("a revision that does not hold the path included"), but no subtest makes such a revision. Every revision `PathRevisions` lists for the stencil is a seed commit that adds or changes the path. Nothing deletes it, so `nil, false, nil` and the caller's skip go untested.
   - Evidence: `internal/fabricengine/stencilhistory_integration_test.go:21-122`. Its only commits are `seedStencil` calls through `CommitSeededStencils` (lines 53, 57, 77, 101, 109 of the file).
   - Fix: plan a subtest that deletes the stencil in a revision between two seeds, or drop the claim and give the read a test row of its own.

2. LOW, consistency. `_lym/plan/04-code-tip-settle-core.md`, `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` row for `ReturnToPreviousTransition`.
   - Summary: "the records branch's local and origin tips unchanged, so nothing was fetched" does not show the refusal comes before the fetch. A fetch moves only the remote-tracking ref, never the local branch or origin's branch. So the D13 placement "before any fetch" can move after `repo.Fetch()` and the row still passes.
   - Evidence: `internal/fabricengine/codetipsettle.go:58-66`, where `Fetch` runs right after the namespace read.
   - Fix: assert that `refs/remotes/origin/&lt;records branch&gt;` is unchanged after origin has moved, or that `FETCH_HEAD` is untouched.

3. MEDIUM, design. `_lym/plan/08-bolt-and-hub-pull-verdicts.md`, Bolt pull paragraph.
   - Summary: `BoltPullFacts` holds only `ReplayDirty` and `ReplayDiverged`, and the listed answers end at "a dirty replay skips… a diverged replay skips". Today a replay error of any other kind is returned as the error (`bolt.go:381-382`). That includes card 5's new seam refusal from `withoutFinalizeEntered` and `ErrReplayerMissing`. The judge names no answer for that state, so a faithful port reads it as done and swallows the error. Card 5's `TestReplayRefusesAnUnsuppliedCodec` `Bolt.Pull` row relies on that error coming back.
   - Evidence: `internal/fabricengine/bolt.go:371-383`.
   - Fix: state that any other replay error stays an engine return before the judge is asked, or add a fact and answer for it.

4. LOW, consistency. `_lym/plan/03-run-record-seams.md`, the partial-install paragraph, read with card 5's `finalizeEnteredRead`.
   - Summary: card 3 says the partial installs read "a path of the test's own and never a nil function". But `newTakeoverFixture` sets only `TreeStatusRel` and `StatusLock`, and card 3 adds only `RunsRootRel`, `RunDirRel` and `SelfRunID`. Card 5 makes the replay's Finalize check call `RunRecordPaths.StatusFile`. `RefuseUnsupplied` checks only that the seam pointer is set, not its fields (`requiredseams.go:88-93`). So a replay of an ended, not handed-over run under that fixture would call a nil `StatusFile` with no refusal.
   - Evidence: `internal/fabricengine/takeoverrun_integration_test.go:49-52`; `internal/fabricengine/replay.go:277`, `:305`.
   - Fix: add `StatusFile` to `newTakeoverFixture`'s install, or narrow the claim to the fields its verbs read.

Tool calls:
- One Bash call read `pushClassified` (`pushclassified.go:143-215`), `setAsideTag` (`replay.go:550-580`), the seeding lines of `stencilhistory_integration_test.go`, and the `SkipGit` returns of `FastForwardPair`/`fastForwardWeft`. The manifest had none of `pushClassified`'s retry error handling, `setAsideTag`'s empty-slug branch, the stencil test's commit shapes or the fast-forward's `SkipGit` path.
