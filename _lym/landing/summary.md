# boardengine: share the git tests' hubs and drop corner rows

`internal/boardengine`'s git-running tests build fewer pairs, hubs and clones.
Most of their git processes come from pairs added per test through `fabricengine.Add`, so this change cuts those first.
Only the files whose tests run git change; production code does not.

## What changes

- `TestReconcileOrigin_EndedRuns` runs every hub-scope ended-run case on one hub with one reconcile.
  The hub holds eight pairs; before, two hubs held thirteen.
  The cases kept are: `land` stays active because of its pair's own run record, `mine` stays active because its entry is in a local-only Bolt commit,
  `landed`, `removed`, `dirty`, `finalize`, `stopped` and `plain` are torn down or left in place, and `ghost` has no pair.
  The earlier-snapshot flag is now asserted on `removed`'s teardown request, so the `snapshot` pair is gone.
- The failed-push case, where only a moving reconcile drops the record of a branch that is no longer local,
  now runs on the Bolt replay case's hub, through that case's judge-only and moving reconciles.
  The Bolt replay case moves from `TestReconcileOrigin_OwnedElsewhere` into `TestReconcileOrigin_EndedRuns`.
- The one-repository case of `TestBoltReplayByEntry` gets its other machine from a plain clone of the origin,
  which commits on the board's ref and pushes.
  Before, it was a second hub wired through `hubforge.CloneSecond`.
- `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` is folded into the board-write step of `TestSync_Scenario`.
  That step now asserts that the sync commit holds `board.json`, the readme, `board-data.js` and `board.html`.
- `TestBoard_SetStatusPushed` keeps only its unreachable-push row.
  The rows of `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` now also assert the local status,
  so they cover everything the dropped row asserted: no error, the status on origin before the call returns, and the local status.

## Dropped assertions

- The `raddlefile`, `raddleback`, `pruned` and `removedraddle` rows are dropped.
  Each is a rule that `fabriccore`'s tier0 tests `TestFinalizeEntered` and `TestEndedRuns` already cover:
  Raddle-File at done, Raddle-File at removed, a Raddle-Write run with no Finalize row, and a run that is done in origin's history.
  The engine reads those rules take are still covered: `land` and `finalize` show the reconcile reading the pair's own run record,
  and `removed` shows it walking origin's board history.
- The `repo_advanced` mutation of the Bolt to origin's head is no longer asserted in the hub-scope reconcile.
  The shared hub's Bolt holds `mine`'s local-only commit, so that reconcile replays the Bolt instead of fast-forwarding it.
  The Bolt replay case still asserts that a reconcile brings the Bolt to origin's head.

Both appear as `Loosened-Check` trailers on the branch.

## To check

The change does not measure how many git processes the package runs per test run.
Compare the next test run's cost line for `internal/boardengine` with the one before this change, 5,382 git processes on tier1.

## Merge danger

**Door:** two-way
**Blast radius:** tests
