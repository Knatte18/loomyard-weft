```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F8 proposal as carried out (a timestamped test ledger and a new push-retry row).

**MEDIUM: the floor on the pull path still has no test that catches its loss**

- **Changed text:** `internal/fabricengine/broadsync_test.go`, row `ReplayReadsNoLedgerHistoryBehindTheLocalBoardCommits`, added as F8's fix.
- **Problem:** the reviewer's proposal drives only `PushPairAnchored`, that is `retryWeftPush` → `weftEndedByOrigin` → `readEndedSet(..., candidates.floor)` at `pull.go:670`. The `lym fabric pull` path builds its own facts in `readWeftEnded` at `internal/fabricengine/pull.go:473` (`Floor: candidates.floor`) and never goes through `readEndedSet`.
- **Concrete case:** delete `, Floor: candidates.floor` at `pull.go:473`. The new row still passes. The pull then walks the whole ledger history again for a stamped slug that origin's tip does not hold, which is the defect this task is named for.
- **Evidence:** a grep for `\.Floor\b|Floor: +candidates|readWeftEnded` over `internal` and `cmd` finds no test that reaches `pull.go:473`. The `.Floor` hits in tests are host-git, tool and Slack floors, and `endedLedger` is used only by this push test.
- **What closes it:** the same board state driven through `Pull` (the stale run's records commit kept rather than set aside), as a row or assertion beside the new one. I have not run or checked that setup.

The rest of the proposal holds: the optional `@&lt;stamp&gt;` parsing leaves the other rows' data unchanged, and the red check shows the new row fails when `weftEndedCandidates` returns no floor.

Calls made:
- One grep over `internal` and `cmd` for floor users, `readWeftEnded` and ledger registrations; my context did not show which other tests reach the pull path.
