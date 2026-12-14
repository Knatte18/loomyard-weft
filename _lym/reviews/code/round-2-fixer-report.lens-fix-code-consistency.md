```yaml
lens: fix-code-consistency
outcome: reported
```

Task: code-consistency check of the F8 fix (test row in `broadsync_test.go`, commit 3363b2a38).

**Sets left unchecked:** F8, the set of sites that carry the floor to the ledger walk. F7 is decision class and not mine to check.

**Findings**

1. **LOW**: the new row `ReplayReadsNoLedgerHistoryBehindTheLocalBoardCommits` covers only the push-retry consumer of the floor.
   - **Covered:** `weftEndedCandidates` → `weftEndedByOrigin` → `readEndedSet` (`internal/fabricengine/pull.go:670`).
   - **`lym fabric pull`, weft side:** `readWeftEnded` copies `Floor: candidates.floor` separately (`pull.go:473`).
   - **Bolt side:** `readEndedCandidates` sets `Floor: floor` (`bolt.go:484`), and `endedByOrigin` passes `floor` to `readEndedSet` (`bolt.go:502`).
   - **Evidence:** the only `RegisterBoltReplayer` call in the `fabricengine` and `fabriccore` grep is `broadsync_test.go:335`, inside the push test. No row there can see the floor go missing at those three sites. This rests on reading the code; I did not mutate or run anything.
   - **Why it matters:** the review's `### No test catches the floor failing to reach the walk` block names this gap: "neither notices when `Floor` goes missing between `weftEndedCandidates` or `readEndedCandidates` and `readEndedSet` or `readEndedStep`". The `readEndedCandidates` half is still open.
   - **Scope:** the F8 `fix` key asked only for the push-path row, and that was done. No wrong behaviour ships. The fixer can add coverage for the other sites or record them as uncovered.

The rest agrees: the `endedLedger` doc and the test function's doc match the new behaviour, rows that write plain slugs parse as before, and I found no other `endedLedger` twin.

**Tool calls**
- Grep for floor and ledger-registration sites in `internal`: my context did not show every consumer. The output was too large to use.
- The same grep narrowed to `fabricengine` and `fabriccore`: needed to list the sites that carry the floor and the tests that register a ledger.

I created no throwaway repositories.
