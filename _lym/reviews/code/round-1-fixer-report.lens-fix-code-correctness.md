```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set.

**MEDIUM: F3, `internal/shedengine/takeoverrun_integration_test.go`, row `ARunOriginEndedAndARunHandedOverAreBothSetAsideInOneReplay`.** The new setup no longer fails if the records push stops fetching the board, and commit `4e5bf09fe` has no `Loosened-Check` trailer.

- **Before:** `gitkit.CommitOnBare` put the done entry on origin only. The hub's board checkout and its tracking ref stayed stale.
- **Why that mattered:** `weftEndedByOrigin` (`internal/fabricengine/pull.go:487-500`) "reads the Bolt checkout's origin tip as last fetched" and reads no network. The row therefore passed only because the rejected push calls `fetchBoltBranch` first (`internal/fabricengine/pushclassified.go:1004`).
- **After:** `UpsertTask` plus `SetStatusPushed` write through this hub's own board checkout, so its local HEAD and tracking ref already hold the done mark. With `fetchBoltBranch` deleted, the row would still set `ended` aside and pass.
- **Possible fix:** write the done entry through the board's writer on a second clone of the hub (`hubforge.CloneSecond`), so this hub's board learns of it only by fetching.
- **Not checked:** whether another test guards that fetch. I traced this statically and did not run it with the fetch removed.

I found nothing in the changes for F2, F4–F7, F9 or F10.

Tool calls:
1. Grep for `readEndedSet`: my context lacked the readers of the ended set.
2. Read `pull.go` (515-545) and grep plus read of `pushclassified.go` (905-940): my context lacked how the push picks the board ref.
3. Read `pull.go` (470-515): my context lacked `weftEndedByOrigin`'s ref and its no-network contract.
4. Grep for board fetches on the push path and read `pushclassified.go` (350-368): my context lacked where the board is fetched.
5. Read `pushclassified.go` (990-1135): my context lacked the rejected-push path's order of fetch and read.
