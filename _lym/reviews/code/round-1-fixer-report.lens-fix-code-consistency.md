```yaml
lens: fix-code-consistency
outcome: reported
```

No findings of MEDIUM or BLOCKING severity. One LOW.

I checked the finding sets for F1, F3, F5 and F6 with the following results:
- **F1 and F5:** a repo-wide search for the old wording ("holds commits its upstream lacks", "upstream does not contain", "would overwrite an uncommitted change") finds no stale copy of the changed text. The other hits are unrelated messages.
- **F3:** the only caller of `retryBoltPush` is `Bolt.PushRecorded` (`bolt.go:181`). `realignOrReplayBoltOntoUpstream` is reached only from the now-moved retry, and `replayBoltOntoUpstream` only through it. No other in-process route into the replay remains.
- **File moves:** `doc.go`, `PATTERN.md`, `docs/overview.md` and `pattern/` hold no reference to `pushclassified`, `retryBolt` or `hostrecords`, so moving `retryBoltPush` left none stale.
- **F6:** a single-line change, so there is no set to check.

**LOW:** `Bolt.PushRecorded`'s doc comment (`internal/fabricengine/bolt.go:171-175`) was not updated.
- It still says "The replay fetches holding no lock, then runs under the push lock and then the board write lock", and "the replay's fetch runs before that lock is tried".
- Inside a tent for the hub's own board, `retryBoltPush` now has the host do the fetch and replay, and it runs no in-process fetch or write-lock attempt there.
- The twin comments on `Bolt.Pull` and `PullThenCommitWritten` were updated for tents, so this one is the sibling left behind.

Findings whose set I left unchecked: F2 (the other callers of `headOrEmpty`, and whether `HubSidePull.Grew` has consumers beyond `hubMovedOrCurrent`) and F4 (a sibling test that depends on records-branch state after the extended subtest leaves an unpushed local commit).

Throwaway repositories created: none.

Tool calls:
1. Searched the repo for the old refusal and doc wording, to find stale twins.
2. Searched `internal` for callers of `retryBoltPush`, `realignOrReplayBoltOntoUpstream`, `replayBoltOntoUpstream` and `runBoardPull`, because my context lacked the full caller set.
3. Searched `doc.go`, `PATTERN.md`, `docs/overview.md` and `pattern/` for references to the moved or changed files, because my context lacked them.
