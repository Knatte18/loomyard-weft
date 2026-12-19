```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the changed tests in `internal/boardengine`. I walked each changed function and branch with one concrete case.

**List: function or branch, the case I ran, verdict**

- **`TestBoltReplayByEntry/ARejectedBoardPushReplaysOntoOriginInAOneRepositoryHub`** (boltreplay_integration_test.go:533-566). Correct.
  - The case: the plain clone fetches the board ref into a local branch, commits `first-entry` and pushes it to the ref.
  - The hub's Bolt then commits `second-entry` and pushes from a stale tip.
  - Origin rejects that push and the replay lands it, so the assertion expects both slugs on the origin ref.
  - Failure of each setup call: every `gitkit.Git` call fails the test, so no state is left half-built and unreported.
- **`TestReconcileOrigin_EndedRuns`, shared hub-scope subtest** (originreconcile_integration_test.go:225-377). Correct for every row the diff changed.
  - `land` (status Land, history Finalize, done on origin): active, through `RaddleFileAtDone`/`AFinalizeHistoryRow` logic, no teardown.
  - `removed`: it is live in the published commit and absent at origin's tip. The history walk reads it live, so its row is ended "removed", with `Removed` true and one teardown.
  - `set-aside/removed/abc123`: `callFor("removed")` expects `EarlierSnapshot`. That flag comes from the tag's existence, not from how the entry ended, so it still holds.
  - `mine`'s local-only Bolt commit makes the reconcile replay the Bolt where it fast-forwarded before. The replay only adds `mine`, so no set-aside tag can reach the landed mutation filter (`strings.HasPrefix(mutation.Detail, "set-aside/landed/")`).
  - `ghost`, `dirty`, `finalize`, `stopped` and `plain` keep the same inputs they had before the diff.
  - Not diff-introduced (pre-existing): `mine`'s row would also read active if the engine ignored the local-only Bolt commit, because a slug absent from origin's tip and history is never ended. The setup is unchanged from the base, so I raise no finding.
- **`TestReconcileOrigin_EndedRuns`, merged Bolt-replay and failed-push subtest** (lines 413-488). Correct.
  - `boardkit.InstallReplay` now sits at the parent (line 181), and its cleanup runs after the parallel subtests.
  - The judge-only reconcile leaves both failed-push records and reports `needs_replay`. The moving reconcile moves the Bolt to `originHead`, makes one set-aside tag and drops `vanished`.
  - The only `tag_created` entry is the set-aside tag, because dropping a failed-push record writes no tag.
- **`requireFailedPushes`** (lines 427-442). Correct.
  - With an empty `want` and a nil `got`, `slices.Equal` is true.
  - `slices.Sort(want)` sorts the caller's variadic slice, which here is always a fresh literal.
  - An error from `ListFailedPushes` calls `Fatalf`, so it is not swallowed.
- **`TestBoard_SetStatusPushed`** (statuspushed_integration_test.go:60-88). Correct.
  - The case: an unreachable push URL. The test expects the backoff delays 1s, 2s and 4s, `ErrOwnerOriginUnreachable`, an empty origin status (the old row's zero `wantOriginStatus`), a local status of done and a moved head.
  - Every expected value matches the old row.
- **`TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`, added local-status check** (lines 166-168). Correct.
  - After a successful `SetStatusPushed`, `localStatus` reads done.
- **`stepSyncBoardWriteCommitsEveryFileItMadeWithNoLockFile`** (sync_integration_test.go:269-300). Correct.
  - The case: `Sync(path, false, false)` runs after a `SkipGit` upsert with readme `Home.md`. HEAD is the sync commit, and the earlier steps never wrote `board.json`, `Home.md`, `board-data.js` or `board.html`.
  - So all four appear in `show --name-only HEAD`, and the clean-tree and no-lock checks are unchanged.
  - This differs from the folded test, which used skip-push and `README.md`. The file set it asserts is the same, under the step's own readme name.

**Findings:** none.

**Tool calls**

1. Read `sync_integration_test.go` lines 88-104 and 266-300, for the scenario's step order and the folded step's `Sync` arguments. My context held only the diff hunk of the step, not its `Sync` call or the steps run before it.

I created no throwaway repositories.
