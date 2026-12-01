# Cut duplicate fabricengine pull, replay and reconcile tests

Commit `07b2df8e6` (`fabric-core-pull-replay`) grew the fabric test code instead of shrinking it.
This change deletes tests in `internal/fabricengine` that repeat a rule another test already guards at the same or a lower tier.
It touches test files only; no production code changes.

Over the ten test files it touches, the diff adds 69 lines and deletes 343, a net of -274.
Two earlier figures for `07b2df8e6` give two results:

| Measure | Net before | Net after this change |
| --- | --- | --- |
| Landed commit's own count over the three fabric packages | +162 | -112 |
| Test files of the three fabric packages over its review range (1928 added, 1604 deleted) | +324 | +50 |

The net is negative on the landed commit's count and still positive on the review-range count.
Closing the remaining +50 needs a further cut, mostly in `internal/fabriccore/pull_test.go`.

## What goes

- `TestPull_EmptyIndexNoDrift`, whose rewrite and no-reconcile path the other rewrite cases in `pull_integration_test.go` already cover.
- The marker-change stop row of `TestPull_WeftDivergedWarpAdvancesCleanly`, a single-row table with no second case.
- The empty-replay weft row of `TestPull_ReflogJudgesUnpushedAndRewinds`.
  `TestRecordsReplay` guards it, and now also covers a commit that is empty only once replayed.
- `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails`.
  The refspec-refusal test in `codetipsettle_integration_test.go` takes over its refusal as a `Pull` row.
  That test now checks the full restore command and that the records store `HEAD` stays put.
- The second, up-to-date `PullHub` call in `hubpull_integration_test.go`.
- The no-replayer cherry-pick row in `boltreplayers_integration_test.go`.
- The seed-commit row of the diverged Bolt pull case in `boltpullfirst_integration_test.go`.
  The surviving case keeps the way-forward and logged-once checks.
- The prime weft and run-scope weft lock rows of the held-lock case in `originreconcilemoves_integration_test.go`; the Bolt push lock row stays.
- The record-entry assertions in `TestFastForwardPair_MovesBehindPairToUpstream`.
- The post-truncation `AnchorRel` fallback check in `reconcile_empty_anchor_integration_test.go`.
- `TestHealthy_RealDirNotAJunction` in `reconcile_stale_registration_test.go`.

## Design decisions

- A test is kept only where it alone guards a rule at the lowest tier that can check it.
  Where a deleted test held an assertion that another test could carry, a surviving test took it over, as with the refspec refusal and the replay drop.
- Some guards are given up outright, and nothing replaces them:
  - the `PullHub` second call reporting every side up to date with no mutation;
  - a marker change on origin stopping `Pull` with a way forward naming `--set sub` and both heads unmoved;
    the sibling stop rows still assert the `WeftStopError` wrapping `ErrAnchorChange` and the shape of its way forward;
  - `Pull` reporting no weft pull beside the refused records store, since the new `Pull` row reads only the error;
  - a replay over a seed commit dropping it and restoring the original Bolt tip;
  - the cherry-pick replay with no replayer registered;
  - the mutation-record kinds and details `FastForwardPair` writes;
  - the "warp `_lym` is not a junction" reason of `Healthy`;
  - the empty-is-absent anchor fallback of `lymcwd.NamedWorktree` on a blank marker;
  - the busy and unmoved outcome under a prime weft or run-scope weft write lock.

## To check by hand

- The reconcile test files in `internal/fabricengine` were cut where duplicates showed, not checked whole.
- Confirm that each guard listed under "Design decisions" as given up is one you accept dropping.
- No test run is recorded for this change; run `internal/fabricengine`'s tests before merging.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
