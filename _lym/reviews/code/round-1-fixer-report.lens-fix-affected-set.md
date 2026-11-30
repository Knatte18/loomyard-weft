```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each set-premised finding's search to see that the fix covers every member.

Findings left unchecked: none.

**Result: no findings.**

- **F1:** the refused-continue, exit-0 and failed arms of `Advanced` each have a row. The other non-zero codes take the same arm as the failed row.
- **F3:** the early returns between `collectExits` and the planning loop (`Runs`, `recordOwed`, `ReadState`) all come before the new clear.
- **F4:** the `flight{...}` literals in non-test code are in `parked.go:147`, `passes.go:440` and `starts.go:390`. The first is pinned by the parked subtest and the second by the loop table. The third keeps a zero snapshot on purpose, and the first-pass test covers it.
- **F5 and F8:** the closed-channel row is there, and the floor assertion runs on every row.
- **F7:** `nextWait`'s doc, parameter, caller variable and test field all say wake or woke.

Outside the review's sets, so not counted as findings:
- The `wakeFloor` comment (`loop.go:26`) still says "coalescing events and timers alike" and does not name pass exits. The fix did not touch it.
- No row in the new loop table moves the producer without also growing the history. The review did not ask for that case, and I did not check whether another test covers it.

Tool calls:
1. `git grep` for `flight{` and `d.flights[...] =`: my context did not show every construction site across the package.
2. `git grep` for event, exit-wake and `exitsRead` mentions: my context lacked a search of `doc.go`, `starts.go` and the pattern file.
