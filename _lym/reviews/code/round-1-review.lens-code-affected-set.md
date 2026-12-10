```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc, rule and marker that reads it, and checked whether the diff leaves any of them wrong.

**List: each change, what reads it, and whether it is covered**

1. **`pusherVerb` and `isPusherCommand` (new, `smoke_helpers_test.go:380-391`)** — covered.
   - Readers: `waitForFixtureProcessesToExit` and the `APusherAtOnce` row (`fixtureprocesses_integration_linux_test.go:37`).
   - The source of the words is `fabriclayout.PusherCommand`. Every production spawner builds its argv from that same function: `fabricengine/spawn.go:78`, `runpusher/start.go:264` and `boardengine/spawn.go:51`. So a real pusher's argv always holds `loom pusher` side by side.
   - No other reader exists.
2. **`waitForFixtureProcessesToExit` now kills the pusher at once** — covered.
   - Every fixture that calls it is in `internal/loomcli`.
   - Its doc comment is updated to match.
   - No pattern, doc or stencil describes the 10 s wait for the pusher.
3. **`TestWaitForFixtureProcessesToExit_KillsAProcessThatOutlivesItsPatience` renamed** — covered.
   - Its `//testtiming:keep` marker is kept, directly above the renamed `func`.
   - The old name survives only in `docs/research/.../tests.tsv` and similar files. Those are measurement reports, which are exempt.
4. **`plainPushRunSlugs` and two start states removed from `runsHubStartStates`** — covered.
   - The only callers of `newRunsFixture` left are `parentpush_integration_test.go:281` and `landlocally_integration_test.go:124`. Both use `{"one","two","three","four"}` with `worked=true`, a state that is still listed.
   - No caller passes `false` any more.
5. **Three parent push tests folded into `TestParentPush_FlowOverOneHub`** — the code side is covered, but the commit message is not:
   - No live reference to the old names is left, outside the research data files.
   - The helpers `prune`, `makeBoardOriginRefusePushes`, `landUnderAnotherCommit` and `boardRefusesPushes` were removed along with their only users.
   - The file header was updated.
   - The commit message of 5188d8cfb claims the dropped decisions stay pinned by runpusher's tests. Finding F1 shows that claim is wrong for several scenarios.
6. **Subjects, wiring and notice tests merged** — covered.
   - No live references to `TestCodeSubject_Real`, `TestTaskMergeBase_FollowsTheMergedTip`, `TestDarnDeps_BranchWorkSeams`, `TestHaltNoticeSeams_*`, `TestVerifyBudgetNotice_*`, `TestGoDriverDeps_*`, `TestWire_DescribeTable*` or `TestLandingDeps_DriftVerdict_*` remain, outside the research data.
   - None of these tests carried a `//lym:seam`, `//lym:guard` or `//testtiming` marker at the base, so the merge lost no marker.
   - `internal/battencli`'s `TestWiredStartPusher_StartsThePrimesPusherAndAStandingPairs` is a different test, not a stale copy.
7. **`startpusher_test.go` deleted** — covered.
   - Its check is now the `StartPusherAsksForThePairsPusher` step in `wiring_publish_integration_test.go`, with the same assertions.
   - Nothing else references the file.
8. **`resetDiscussionState` (new)** — covered. Its only callers are the two discussion tests.
9. **Research outcome lines (`docs/research/README.md` and the report preamble)** — covered.
   - Status stays `open`, and the index entry's outcome opens with `open` and agrees with the preamble, as `PATTERN-research-preamble` requires.
   - Naming the task slug in the outcome follows the convention of other entries in the index.
10. **Declared PATTERN changes** — none were declared, so there is nothing to check.
11. **`Pattern-Departure:` trailers** — none are in the range, so there is nothing to check.

**Findings**

- **F1 — MEDIUM, consistency.** `internal/loomcli/parentpush_integration_test.go` (commit 5188d8cfb's message).
  - **Summary:** the commit message says "The decisions the dropped scenarios walked stay pinned by runpusher's TestDecideParentPush and TestRun". For several of the dropped scenarios, no row in those tests exists.
  - **The scenarios with no row:**
    - an owed hand-over made again, through `payOwedSteps`;
    - `RecordLanding` of a done or pruned run recording nothing;
    - a lost ledger re-recorded past Finalize through `Ahead`;
    - a done write behind a board origin that refuses pushes, with no code push made behind origin;
    - a failed done write holding back no push of a later landing;
    - a done write that fails for a reason other than a missing entry returning its error;
    - the `settleRefused` variant of the origin-only hand-over;
    - a dropped run owned elsewhere being reset and handed over;
    - the beam's dropped-landing refusal naming the `` `lym fabric push` in `` step.
  - **Evidence:**
    - `internal/runpusher/parent_decide_test.go:31-97` holds only `decideParentPush` rows.
    - `internal/runpusher/run_test.go:217-501` has no hand-over, `RecordLanding` or done-write row.
    - `parent.go:379-425` (`payOwedSteps`) and `parent.go:790-804` (`RecordLanding`) have no tier0 test.
    - The change description (`_lym/landing/summary.md:59-60`) itself says the last four scenarios lost their proof.
  - **Fix:** either correct the claim (the message cannot be amended, so this falls to the change description and the test file header), or add the missing rows. Deciding whether the lost coverage is acceptable belongs to the tests lens and the handler.

No other member of the affected set is left wrong.

I made no throwaway repositories.

**Tool calls**
1. A grep for the removed test names and helpers across the repository, and for the test-speed marker rules. The context had no repository-wide search.
2. The base and head `//lym:` and `//testtiming` markers in the changed test files, and the readers of `runsHubStartStates`. The context showed only the diff hunks, not the markers at the base.
3. The callers of `newRunsFixture` and the readers of `pusherVerb`, to confirm no caller still needs a removed start state. The context lacked the other callers.
4. The production callers of `PusherCommand`, to confirm that real pushers' argv carries the matched words. The context lacked the spawn sites.
