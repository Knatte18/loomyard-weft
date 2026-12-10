```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **Prune keeps a store while an entry it names is still on the board.** A break here would delete data the slug guard and the done marker still need. Pinned by the rows `AnOpenFiledEntryKeepsTheStore` and `AnOpenSketchEntryKeepsTheStore` of `TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft` (`internal/boardengine/board_test.go`, diff 004 lines 128–131). Each row checks both `RaddleStores` and whether the directory still exists (diff 004 lines 154–160).
2. **Prune removes the store once the Sketch and every filed entry are off the board.** Pinned by the row `EveryEntryDoneRemovesTheStore` of the same test, which asserts `RaddleStores == ["plan"]` and that the directory is gone.
3. **A dry run removes nothing and reports the store it would remove.** Pinned by the row `ADryRunReportsTheStoreAndKeepsIt` of the same test: it expects `["plan"]` and a directory that still exists. The dry-run half of `TestPruneRemovesDoneEntryAndDesignDocKeepsAbandoned` still covers dry-run entry removal (`board_test.go` around lines 335–350).
4. **An unreadable `store.json` keeps every store while the entries still prune.** No test pins this. If it broke, the likely result is a refused prune, not lost data: the fallback is the empty `RaddleStore{}`, and `offBoard` returns nothing for it (`raddlestore.go:70–83`). It is not critical, so it is no finding.
5. **`lym report raddle` reads a store a prune removed from the board's history.** Pinned by the new row `AStoreAPruneRemovedIsReadFromTheBoardHistory` of `TestComputeRaddle` (`internal/reportengine/raddle_test.go`, diff 007 lines 179–192). Its fake commit deletes all three store files, so the deletion check at `commit.SHA` and the read at `Parents[0]` both run. A store still at the tip (`theta`) sits beside it. The report loses no data, so this is not a critical behaviour, but it is covered.
6. **The existing tests the diff edits** (`runlock_test.go`, `raddleproposal_test.go`, `TestPruneRemovesDoneEntryAndDesignDocKeepsAbandoned`) only change to read `PruneResult.Removed`. Their assertions are as tight as before, and each test still checks what its name says. `TestRaddleProposal` now says "the Sketch entry alone", which matches its setup: the filed parts stay open, so the store stays.

**Findings**

None.

- No critical behaviour is left untested.
- The diff adds no narrow test that one broad test could hold. The new prune test is a single table that holds its store cases as rows, and the report case is a row in the existing `TestComputeRaddle` table.
- No check was loosened, and no assertion is tautological: the expected values are literals.

Tool calls: none. I created no throwaway repository.
