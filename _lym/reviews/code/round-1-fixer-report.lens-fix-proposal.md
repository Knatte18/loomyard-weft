```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out for F1, F2, F3 and F5 by building cases where they are wrong.

**BLOCKING: the F1 upper bound drops the run of the part whose landing removes the store**

- **Changed text:** `internal/reportengine/raddle.go`. `listStoredSketches` sets `removedAt: commit.Committed`, and `runsWhileLive` drops a tag whose `Committed` is after `removedAt`.
- **Summary:** the archive tag of the last filed part is committed after the board commit that removes the store. That part's run is therefore cut from the removed store's row. Its cost is missing and the part shows in `Unlanded`. Before this fix the row was right.
- **Evidence:**
  - The landing's `Call` runs the board prune as one of its own steps (`internal/battenshed/land.go:224` and `:275`, through `PruneBoard` → `Board.Prune(true)` in `internal/battencli/land.go:177`). When the last filed part lands, that prune deletes the store, and the async pusher commits the deletion.
  - The archive tag names the weft branch tip read at teardown: `fabriclayout.ArchiveTagName(slug, tip)` in `internal/fabricengine/remoteteardown.go:354`, and `ArchiveTagName` builds the name from the tip (`internal/fabriclayout/refnames.go:47`). Teardown runs after the landing, and the records still take commits after the Land step, such as the persisted status of the Land row itself.
  - So `tag.Committed` &gt; `removedAt` for that part. The fixture hides this: in both `EachStoreOfAReusedPartSlugCountsOnlyItsOwnRuns` and `AStoreAPruneRemovedIsReadFromTheBoardHistory` the tag is committed at `at(40)`, before the removal at `at(60)`.
- **Change that avoids it:** drop the `removedAt` bound. Give each tag to the store of that part slug with the latest `Created` that is not after the tag. In other words, the older store's upper bound is the next store's `Created`, never its own removal time.

**F2, F3, F5:** I built no failing case.

- **F2:** `pruned.RaddleStores` is never nil. `offBoard` returns `[]string{}`, and F3's `make(..., 0)` keeps it non-nil. The dry run reports the same set the apply would remove.
- **F3:**
  - No test asserted that `Prune` returns an error when a store removal fails.
  - The `raddle_stores` output of `lym board prune` and of the landing log now leaves out a store it failed to remove, which matches the "removed" wording at `internal/boardcli/cli.go:367`.
  - A partly removed directory that has lost its store.json is not retried, but the warning names its path, as the fix asked.
- **F5:** the new line agrees with `internal/boardcli/cli.go:367`.

I created no throwaway repositories.

Tool calls:
1. Grepped for stale sibling text and the writers of `Created`, because my context did not show the other users of `RaddleStores` or where the store record is written.
2. Read `entryTime` and checked `board_test.go` for prune error tests, to see how `Created` is truncated and whether F3 broke a test.
3. Grepped `internal/battencli/land.go` for when the landing prunes, because the timing of the prune against the tag was not in context.
4. Grepped `internal/battenshed` for `PruneBoard` and archive-tag calls, to find the landing's step order.
5. Read the step list in `internal/battenshed/land.go`, to confirm the prune is a step inside the landing.
6. Read `refnames.go` and the call sites of `ArchiveTagName`, to confirm the tag names the weft tip read at teardown, after the landing.
