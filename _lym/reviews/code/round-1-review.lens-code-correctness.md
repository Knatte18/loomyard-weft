```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over `2d91caf22..HEAD`, by hand-running each changed branch, fake and assertion on concrete input. I ran no tests.

**List**

*Production*
- `mergereasons.go`, comment only: "The set is declared in this file alone." Searched for each reason string and each `MergeReason… =` declaration in non-test Go under `internal` and `cmd`; all are in this file. Correct.

*Shared walkers and merged tables*
- `checkFlowEnds`: a row that wants an answer returns before the verdict; a row that wants the empty answer runs it. The verdict on a `goesOn` row is ignored, as `flowEndRow`'s comment says. Correct.
- Pull:
  - `RewoundPrimeReadsOn` (rewound, prime read true, unreached not read) asks for the unreached commit.
  - `ReanchorFailure` gives an advanced code side with stage `reanchor`.
  - `UnsuppliedRefused` gives the refusal.
  - Correct.
- Bolt pull: `AFailedFetchReadsNothingMore` (early judgment unread, upstream known) skips as `fetch_failed`; `OnTheLastAttemptAnUnjudgedRunIsReplayedAsLive` leaves `Ended` nil. Correct.
- Merge-in and merge:
  - All five guard reasons come out in sorted order.
  - A failed record write starts nothing; a failed start lists the undo; a failed reset ends with the record kept.
  - A conflict lists `a`, `b` sorted.
  - `SquashOverridesNoFastForward` gives false.
  - Correct.
- Continue, abort, stage: a failed conclude gives an empty outcome; an empty `WeftOutcome` is refused on continue but reset on abort; a stray path stages nothing. Correct.
- Fast-forward: a merge record with origin unread, a dirty worktree and a head that is no ancestor each give their own refusal. Correct.
- Takeover landing: a rejection at attempt 2 with one backoff delay drops the entry; a failed retry read drops it and words that error. Correct.

*Removal and teardown*
- `TestRefuseRemoval`: an unread origin, a merge under force and a dirty sibling give the right kinds and reads. Outcomes correct; see finding 2.
- `TestRemoval` (removed rows only): `walkRemoval` is unchanged. Correct.
- `TestTeardownResult`: the trimmed `failed` helper leaves `SHA` empty, which `TeardownResult` never reads on a failed action. `unreadable` with detail "unreachable" becomes `ArchiveError`. Correct.

*Rewritten assertions*
- `WeftAnchorStop`: the five rows give the wanted anchor and stop, and `next` is still checked. Correct.
- `AnchorSegmentRefusal`: reserved, link and clean segments. Correct.
- `UnsettledMoveSourceMessage` and `AnchorMoveDestinationRefusal`: changed and free cases. Correct.
- `BoltSquashVerdict` and `JudgeUnansweredSeedPush`: `(gotErr == "") != (part == "")` stops an empty wanted part from matching every error. Correct.
- `JudgeBoltWrittenPaths`: gone, new and old paths in one call. Correct.
- `FirstParentPositions`, the three `PushSide` board refusals, `IntegrateConflictText`, `RemoteDivergenceWayForward`: literal expectations. Correct as far as the added lines show; I did not trace their production bodies.
- `ReplayRule`, `AnUnsuppliedCodecIsRefused`: the right branch is reached, but see finding 1.

**Findings**

1. **LOW, `design`, `internal/fabriccore/replay_test.go:169`**: the diff replaces a literal expected refusal with one computed by the production helper.
   - `ReplayRule` returns `RefuseUnsupplied(...)` (`replay.go:335`), and the row now wants `RefuseUnsupplied(unsupplied, SeamStatusCodec)`. Before, it wanted a literal naming `status_codec` and the way forward.
   - The test-economy rule forbids an expected value from a helper shared with the code under test.
   - Impact is small: a rule that stops refusing still fails the row, and `TestRefuseUnsupplied` still tests the helper. The pull, takeover and code-tip-settle rows already used this form before the change.
   - Fix: restore the literal, or check that `Refusal.Reason` names `status_codec`.

2. **NIT, `design`, `internal/fabriccore/removal_test.go:77`** (line 718 of the inherited dump): the driver still copies `LocalMode: tt.hub.LocalMode`, but the diff removed the only `TestRefuseRemoval` row that set it, `ALocalRemovalOfABranchOwnBySuffixAsksNoOrigin`.
   - The copy is now always false, so the fake suggests a case the table no longer runs. The other `LocalMode` use (line 357) is in `TestRemoval`, which has its own driver.
   - Fix: drop the field from the driver, or restore the row if the `!facts.LocalMode` guard in `RefuseRemoval` should stay tested.

3. **NIT, `design`, `internal/fabriccore/parenttips_test.go:13`**: `TestFastForwardAndParentTips` no longer runs `ParentTipsRule` or `ParentTipsVerdict`; every row drives `FastForwardRule`. The file header was updated and the name was not.
   - Fix: rename it for the fast-forward flow, unless the parent-tips rows come back.

No wrong result, swallowed error or inconsistent failure state found in the changed code.

**Tool calls** (4 of 6; no throwaway repository created)
1. Diff stat, the `mergereasons.go` diff and added lines of the anchor, bolt, commit-guard, detach, drop-local and ended-run tests: the pieces were read before compaction, and these lines were no longer in context.
2. Added lines of the other test files I had only as diff: same reason.
3. Changed lines of `removal_test.go` and `teardownchild_test.go`, plus a search for reason declarations: context held only the final files, and no search backed the new comment.
4. `RefuseUnsupplied` uses before and after, the replay flow diff, the helper's body and `LocalMode` uses in the removal test: needed to tell a new computed expectation from an old one.
